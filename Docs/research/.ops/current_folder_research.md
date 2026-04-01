# .ops 目录研究文档

> 研究对象：`/home/sansha/Github/claude-code-instructkr/.ops/`
> 生成时间：2026-03-31

---

## 一、场景与职责

`.ops` 目录是项目的**代码研究自动化运维脚本集合**，负责支撑整个仓库的自动化代码研究流水线。该目录与 `.cron` 目录（运行时状态/日志/锁文件）和 `Docs/research/` 目录（研究产出）协同工作，构成完整的代码研究基础设施。

### 核心职责

1. **研究蓝图生成**：扫描仓库代码结构，生成待研究项目清单（checklist）
2. **任务调度与分发**：基于 tmux 的多工作进程并行研究任务调度
3. **任务申领与去重**：通过文件锁机制实现分布式任务申领，防止重复研究
4. **研究执行**：调用 Kimi CLI 执行实际的代码研究任务
5. **状态管理**：维护研究进度、生成每日待办、自动清理已完成任务
6. **Git 集成**：自动提交研究成果，支持冲突自动解决

---

## 二、功能点目的

### 2.1 脚本功能矩阵

| 脚本 | 核心功能 | 执行模式 | 关键输出 |
|------|----------|----------|----------|
| `generate_research_blueprint_checklist.sh` | 扫描仓库生成研究清单 | 手动/自动触发 | `Docs/research/blueprint_checklist.md` |
| `generate_daily_research_todo.sh` | 生成每日待办快照 | 手动/自动触发 | `Docs/research/todos_YYYYMMDD.md` |
| `research_guard.sh` | 任务调度、申领、执行主控 | 常驻 worker / 调度器 | 研究文档、日志、状态文件 |
| `cleanup_research_cron.sh` | 清理 crontab 中的研究任务 | 手动触发（完成时自动调用） | 清理后的 crontab |

### 2.2 各脚本详细目的

#### generate_research_blueprint_checklist.sh
- **目的**：建立代码研究的"工作范围边界"
- **行为**：
  - 递归扫描仓库所有文件
  - 识别代码类文件（源码、配置、脚本等）
  - 排除文档类、缓存类、依赖类路径
  - 维护研究状态（pending/done）的持久化

#### generate_daily_research_todo.sh
- **目的**：提供每日研究进度的可读快照
- **行为**：
  - 基于 checklist 统计完成/待办数量
  - 生成带日期标记的 Markdown 待办列表

#### research_guard.sh
- **目的**：研究流水线的"主控制器"
- **行为**：
  - **调度器模式**：启动/管理 tmux 多工作进程
  - **Worker 模式**：执行单个研究任务的生命周期
  - 任务申领、执行、验证、提交的全流程管理

#### cleanup_research_cron.sh
- **目的**：研究完成后的资源清理
- **行为**：
  - 从 crontab 移除研究相关定时任务
  - 防止已完成的仓库继续占用 cron 资源

---

## 三、具体技术实现

### 3.1 关键流程

#### 3.1.1 研究任务生命周期（research_guard.sh）

```
┌─────────────────┐
│  ensure_tmux_workers  │ 调度器模式入口
│  (主进程)        │
└────────┬────────┘
         │ 为每个 slot 创建 tmux window
         ▼
┌─────────────────┐
│  run_worker_loop │ Worker 模式入口
│  (tmux 进程)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│ refresh_checklist │──▶│ 生成/刷新 checklist │
│ _with_lock       │     │ (调用 blueprint 脚本)│
└────────┬────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│  claim_next_task │──▶│ 文件锁竞争申领任务  │
│                 │     │ (CLAIM_LOCK_FILE) │
└────────┬────────┘     └─────────────────┘
         │ 成功申领返回 items_file + meta_file
         ▼
┌─────────────────┐
│ build_task_prompt│ 构建 Kimi CLI 提示词
│                 │ (DIR/FILE_SINGLE/FILE_BATCH 三种模式)
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│run_research_with │──▶│ 轮询多 API Key    │
│     kimi        │     │ 超时控制/错误重试  │
└────────┬────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│verify_reports_  │ 验证产出非空
│   nonempty     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│apply_success_   │──▶│ 刷新 checklist    │
│updates_with_lock│     │ 标记完成项        │
│                 │     │ git commit/push   │
└────────┬────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│ release_claims   │ 释放任务申领锁
└─────────────────┘
```

#### 3.1.2 任务申领机制（分布式去重）

```bash
# 核心锁文件
CLAIM_LOCK_FILE="/tmp/${PROJECT}_research_guard.claim.lock"
CLAIMS_DIR="$LOG_DIR/research_claims"

# 申领流程
1. 获取文件锁: flock -x 7 (fd 7 指向 CLAIM_LOCK_FILE)
2. 清理过期申领: cleanup_stale_claims_under_lock
   - 基于 CLAIM_TTL_SECONDS (默认 7200s) 清理
   - 检查进程存活状态 (kill -0 $pid)
3. 扫描 checklist 中的 pending 项
4. 检查是否已被申领: claim_exists_under_lock (检查 CLAIMS_DIR 下的 .claim 文件)
5. 创建申领文件: claim_create_under_lock
   - 文件名: sha1(key).claim
   - 内容格式: TOKEN\tPID\tTIMESTAMP\tKEY
6. 释放文件锁
```

#### 3.1.3 Kimi CLI 调用流程

```bash
# 配置参数
KIMI_MODEL="k2p5"
KIMI_BASE_URL="https://api.kimi.com/coding/v1"
KIMI_EXEC_TIMEOUT_SECONDS="1200"
MAX_BATCH_BYTES="102400"

# 执行命令
timeout $KIMI_EXEC_TIMEOUT_SECONDS \
  $KIMI_BIN \
  --print \           # 非 REPL 模式
  --yolo \            # 自动确认模式
  --config-file $cfg_file \
  --model $KIMI_MODEL \
  --work-dir $REPO \
  --prompt "$task"

# 多 Key 轮询
- 从 $HOME/kimi_keys.txt 读取多个 API Key
- 失败时轮询下一个 Key
- 维护 key_index 文件记录当前位置
```

### 3.2 数据结构

#### 3.2.1 Claim 文件格式

```
# 文件路径: $CLAIMS_DIR/<sha1(key)>.claim
# 内容格式: TSV
token    pid    timestamp    key

# 示例
claude-code-instructkr-slot1-1854534-1774955104    1854534    1774955115    DIR:.
```

#### 3.2.2 Items 文件格式（TSV）

```
# 文件路径: 临时文件 $LOG_DIR/items.${PROJECT}.XXXXXX.tsv
# 列: line_no    type    path    report_path    size_bytes

# 示例（DIR 模式）
1    DIR    .    /home/sansha/Github/claude-code-instructkr/Docs/research/current_folder_research.md    0

# 示例（FILE_BATCH 模式）
100    FILE    src/main.py    /home/sansha/Github/claude-code-instructkr/Docs/research/src/main.py_research.md    2048
101    FILE    src/utils.py    /home/sansha/Github/claude-code-instructkr/Docs/research/src/utils.py_research.md    1536
```

#### 3.2.3 Meta 文件格式（Shell 变量）

```bash
# 文件路径: 临时文件 $LOG_DIR/meta.${PROJECT}.XXXXXX.env
MODE="DIR"                              # DIR / FILE_SINGLE / FILE_BATCH
TARGET_DESC="DIR .ops"
COMMIT_TITLE="DIR .ops"
BATCH_COUNT="1"
BATCH_TOTAL_BYTES="0"
```

#### 3.2.4 Checklist 格式

```markdown
# Research Blueprint Checklist

Project: `claude-code-instructkr`
Generated at: 2026-03-31 19:05:43 +0800

## Directories
- [ ] [DIR] .
- [x] [DIR] .ops          # 已完成标记
- [ ] [DIR] src

## Files
- [ ] [FILE] package.json
- [x] [FILE] src/main.py   # 已完成标记
```

### 3.3 协议与命令

#### 3.3.1 文件锁协议

| 锁文件 | 用途 | 模式 |
|--------|------|------|
| `LOCK_FILE` | 单 Worker 实例锁 | flock -n (非阻塞) |
| `SCHEDULER_LOCK_FILE` | 调度器单例锁 | flock -n (非阻塞) |
| `CLAIM_LOCK_FILE` | 任务申领互斥 | flock -x (阻塞) |
| `WRITE_LOCK_FILE` | checklist 写互斥 | flock -x (阻塞) |
| `CRON_LOCK_FILE` | crontab 操作锁 | flock -x (阻塞) |

#### 3.3.2 关键外部命令依赖

| 命令 | 用途 | 降级方案 |
|------|------|----------|
| `rg` (ripgrep) | 快速文本搜索 | 自动降级为 `grep -E` |
| `tmux` | 多进程管理 | 降级为单 Worker 模式 |
| `kimi` | AI 研究执行 | 失败退出 |
| `git` | 版本控制 | 失败记录日志 |
| `flock` | 文件锁 | 必需，无降级 |
| `sha1sum` | claim 文件名哈希 | 必需 |

#### 3.3.3 代码文件识别规则

```bash
# 排除目录 (is_excluded_dir)
.git, .cron, Docs, docs, documentation, node_modules, coverage,
dist, build, out, tmp, temp, .cache, .next, .turbo, .venv, venv, __pycache__

# 排除文档类文件 (is_doc_like_file)
README*, CHANGELOG*, LICENSE*, NOTICE*, CONTRIBUTING*, CODE_OF_CONDUCT*,
SECURITY*, AUTHORS*, *.md, *.mdx, *.rst, *.txt, *.pdf, 图片格式等

# 包含代码类文件 (is_code_like_file)
Dockerfile, Makefile, package.json, tsconfig*.json, Cargo.toml, go.mod,
pyproject.toml, *.py, *.js, *.ts, *.sh, *.go, *.rs, *.java, *.yaml, *.yml 等
```

---

## 四、关键代码路径与文件引用

### 4.1 脚本间调用关系

```
generate_daily_research_todo.sh
    └── (调用) generate_research_blueprint_checklist.sh (如果不存在)

research_guard.sh
    ├── (调用) generate_research_blueprint_checklist.sh
    ├── (调用) generate_daily_research_todo.sh
    └── (调用) cleanup_research_cron.sh (完成时)
```

### 4.2 关键函数索引

#### research_guard.sh（1055 行，主控脚本）

| 函数 | 行号 | 职责 |
|------|------|------|
| `main` | 1035-1055 | 入口，模式分发 |
| `ensure_tmux_workers` | 973-1033 | 调度器，管理 12 个 tmux worker |
| `run_worker_loop` | 946-971 | Worker 主循环 |
| `run_worker_once` | 874-944 | 单次任务执行 |
| `claim_next_task` | 444-572 | 任务申领核心逻辑 |
| `build_task_prompt` | 574-676 | 构建 Kimi 提示词 |
| `run_research_with_kimi` | 201-273 | 调用 Kimi CLI |
| `apply_success_updates_with_lock` | 796-849 | 成功后更新状态 |
| `auto_push_with_conflict_resolution` | 275-360 | Git 冲突自动解决 |
| `cleanup_stale_claims_under_lock` | 74-99 | 清理过期申领 |

#### generate_research_blueprint_checklist.sh（145 行）

| 函数 | 行号 | 职责 |
|------|------|------|
| `is_excluded_dir` | 39-46 | 目录排除判断 |
| `is_doc_like_file` | 48-65 | 文档文件判断 |
| `is_code_like_file` | 67-84 | 代码文件判断 |
| 主逻辑 | 86-145 | find 扫描 + 状态合并 + 输出 |

#### generate_daily_research_todo.sh（51 行）

| 逻辑 | 行号 | 职责 |
|------|------|------|
| 统计 | 24-27 | rg 统计 pending/done 数量 |
| 输出 | 29-48 | 生成 Markdown 格式待办 |

#### cleanup_research_cron.sh（59 行）

| 函数 | 行号 | 职责 |
|------|------|------|
| `should_drop_cron_line` | 21-29 | 判断是否为研究相关 cron 行 |
| 主逻辑 | 36-58 | 过滤并更新 crontab |

### 4.3 配置参数汇总

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `KIMI_MODEL` | k2p5 | 使用的模型 |
| `KIMI_BASE_URL` | https://api.kimi.com/coding/v1 | API 地址 |
| `KIMI_KEYS_FILE` | $HOME/kimi_keys.txt | API Key 文件 |
| `KIMI_EXEC_TIMEOUT_SECONDS` | 1200 | 单次研究超时 |
| `MAX_BATCH_BYTES` | 102400 | 批量文件大小上限 |
| `MAX_PARALLEL_RESEARCH` | 12 | 并行 Worker 数 |
| `CLAIM_TTL_SECONDS` | 7200 | 申领有效期 |
| `AUTO_CLEANUP_ON_COMPLETE` | 1 | 完成自动清理 |
| `AUTO_PUSH_ON_CHECKPOINT` | 1 | 自动 push |
| `TMUX_WRAP_ENABLED` | 1 | 使用 tmux |
| `TMUX_SESSION_NAME` | $PROJECT | tmux session 名 |
| `RESEARCH_GUARD_WORKER` | 0 | Worker 模式开关 |
| `WORKER_SLOT` | 0 | Worker 槽位号 |

---

## 五、依赖与外部交互

### 5.1 内部依赖（项目内）

| 依赖 | 路径 | 说明 |
|------|------|------|
| 运行时目录 | `.cron/` | 日志、状态、锁文件、claim 文件 |
| 产出目录 | `Docs/research/` | 研究文档、checklist、todos |
| 代码仓库 | `.git/` | Git 操作 |

### 5.2 外部依赖（系统级）

| 依赖 | 用途 | 是否必需 |
|------|------|----------|
| `bash` | 脚本执行 | 必需 |
| `flock` | 文件锁 | 必需 |
| `tmux` | 多进程管理 | 可选（降级单进程） |
| `rg` / `grep` | 文本搜索 | 必需（有降级） |
| `find` | 文件扫描 | 必需 |
| `git` | 版本控制 | 必需 |
| `kimi` CLI | AI 执行 | 必需 |
| `crontab` | 定时任务清理 | 可选 |
| `sha1sum` | 哈希计算 | 必需 |
| `awk` | 文本处理 | 必需 |
| `date` | 时间戳 | 必需 |

### 5.3 外部服务交互

| 服务 | 接口 | 用途 |
|------|------|------|
| Kimi API | HTTPS REST | 代码研究执行 |
| Git Remote | SSH/HTTPS | 成果推送 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| Claim 文件残留 | 任务被永久锁定 | TTL 过期清理 + 进程存活检查 |
| Kimi API 限流/失败 | 研究中断 | 多 Key 轮询 + 错误重试 |
| Git 冲突无法自动解决 | 提交失败 | 优先本地版本 (--ours) |
| tmux session 异常退出 | Worker 全部终止 | 调度器定期重启检测 |
| 磁盘空间耗尽 | 日志/claim 堆积 | 需外部监控 |
| 单文件过大 | 超出 batch 限制 | 允许单文件特例通过 |

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| checklist 不存在 | 自动生成 |
| 无 pending 项 | Worker 进入 idle_waiting 状态 |
| 所有项完成 | 设置 completed 状态，自动清理 cron |
| Kimi 返回 401/403 | 标记为 key 错误，轮询下一个 key |
| 研究超时 (124) | 标记 exec_timeout，释放 claim |
| 产出文件为空 | 标记失败，不更新 checklist |
| 并行 Worker 竞争 | 文件锁保证互斥 |

### 6.3 改进建议

#### 高优先级

1. **Claim 持久化备份**
   - 当前 claim 文件存储在 tmpfs 可能丢失
   - 建议：定期备份到 `.cron/claims_backup/`

2. **研究任务优先级**
   - 当前按字母顺序处理
   - 建议：支持按目录深度、文件重要性加权

3. **死锁检测**
   - 当前依赖 TTL 和进程检查
   - 建议：增加心跳机制，Worker 定期更新 claim 时间戳

#### 中优先级

4. **研究质量验证**
   - 当前仅验证文件非空
   - 建议：增加内容质量检查（字数、章节完整性）

5. **增量扫描优化**
   - 当前每次全量扫描
   - 建议：基于 git diff 增量更新 checklist

6. **Metrics 暴露**
   - 当前仅有日志
   - 建议：增加 Prometheus 格式指标端点

#### 低优先级

7. **配置热重载**
   - 当前配置为启动时读取
   - 建议：支持 SIGHUP 重载部分配置

8. **Web 可视化**
   - 当前为纯文本日志
   - 建议：简单 HTTP 服务展示研究进度

---

## 七、文件清单

```
.ops/
├── cleanup_research_cron.sh           # 59 行 - 清理 crontab 任务
├── generate_daily_research_todo.sh    # 51 行 - 生成每日待办
├── generate_research_blueprint_checklist.sh  # 145 行 - 生成研究清单
└── research_guard.sh                  # 1055 行 - 主控调度脚本
```

---

## 八、运行时文件

```
.cron/                                 # 运行时目录（与 .ops 协同）
├── research_guard.log                 # 执行日志
├── research_guard.state               # 当前状态
├── research_guard.block_count         # 阻塞计数
├── research_guard.kimi_key_index      # API Key 轮询位置
├── research_claims/                   # 任务申领文件
│   └── <sha1>.claim
├── kimi_config.*.toml                 # Kimi 临时配置
├── kimi_attempt.*.log                 # Kimi 执行日志
├── claims.*.list                      # 当前申领列表
├── items.*.tsv                        # 任务项详情
├── meta.*.env                         # 任务元数据
└── prompt.*.txt                       # 生成的提示词

Docs/research/                         # 研究产出目录
├── blueprint_checklist.md             # 研究清单
├── todos_YYYYMMDD.md                  # 每日待办
├── current_folder_research.md         # 根目录研究文档
└── <path>/
    └── current_folder_research.md     # 目录研究文档
    └── <file>_research.md             # 文件研究文档
```

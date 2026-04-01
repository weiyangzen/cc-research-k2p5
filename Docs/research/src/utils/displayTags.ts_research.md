# Research: src/utils/displayTags.ts

## 场景与职责

该模块提供从文本中剥离系统注入的 XML 标签块的能力。Claude Code 在内部通信中经常使用 XML 标签包裹 IDE 上下文、hook 输出、任务通知等元数据。这些标签不应出现在用户可见的标题、历史记录标题、bridge 会话标题中。模块通过正则表达式安全地移除这些标签，同时尽量保留用户原始输入。

## 功能点目的

1. **剥离显示标签（保留非空）(`stripDisplayTags`)**
   - 使用通用正则 `/<([a-z][\w-]*)(?:\s[^>]*)?>[\s\S]*?<\/\1>\n?/g` 匹配任意小写标签名的 XML 块。
   - 若剥离后结果为空，则返回原始文本（避免显示空白标题）。
   - 用于 `/rewind`、`/resume`、bridge 会话标题等场景。

2. **剥离显示标签（允许空）(`stripDisplayTagsAllowEmpty`)**
   - 与 `stripDisplayTags` 相同，但允许返回空字符串。
   - 用于 `getLogDisplayTitle`（检测纯命令如 `/clear`）和 bridge 标题推导。

3. **仅剥离 IDE 上下文标签 (`stripIdeContextTags`)**
   - 仅匹配 `<ide_opened_file>` 和 `<ide_selection>` 标签。
   - 用于 `textForResubmit`（上箭头重提交）：保留用户输入的合法 HTML/XML（如 `<code>foo</code>`），仅移除 IDE 注入的噪音。

## 具体技术实现

- **通用正则设计**：
  - 仅匹配小写标签名 `[a-z][\w-]*`，因此用户提到的大写 JSX（如 `<Button>`）或 `<!DOCTYPE>` 不会误命中。
  - 使用非贪婪体 `([\s\S]*?)` 配合反向引用 `\1`，确保相邻标签块被正确分离。
  - 未配对的尖括号（如数学表达式 `x < y`）不会匹配。
- **可选属性支持**：`(?:\s[^>]*)?` 允许标签带属性（如 `<ide_opened_file path="...">`）。
- **尾部换行处理**：正则末尾包含 `\n?`，避免剥离后留下空行。

## 关键代码路径与文件引用

- 当前文件：`src/utils/displayTags.ts`
- 被调用方：
  - `src/utils/log.ts` → `getLogDisplayTitle`
  - `src/utils/messages.ts` → `textForResubmit` / `extractTitleText`
  - `src/bridge/bridgeMessaging.ts` / `src/bridge/initReplBridge.ts`
  - `src/components/MessageSelector.tsx`
- 依赖：无外部模块依赖。

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| 无 | 纯正则工具函数，零依赖 |

## 风险、边界与改进建议

- **风险**：通用正则虽然避开了大写标签，但用户若输入小写 HTML（如 `<div>content</div>`）仍会被误剥离。`stripIdeContextTags` 是对此的专门补救，但其他场景仍可能误伤。
- **边界**：正则不支持嵌套同名标签（如 `<tag><tag>inner</tag></tag>`），非贪婪匹配会在第一个闭合标签处停止，导致外层标签残留。当前系统注入标签均为扁平结构，暂不构成问题。
- **边界**：标签属性中若包含 `>` 字符（如在属性值内），正则可能提前结束匹配。系统注入标签的属性值通常经过转义或约束，风险可控。
- **改进建议**：
  1. 建立系统标签的显式白名单（而非完全通用正则），在功能扩展时同步更新，降低误剥离用户内容的风险。
  2. 若未来需要支持嵌套标签，考虑使用轻量级 XML/HTML 解析器替代正则。
  3. 为 `stripDisplayTags` 增加可选的 `allowedTags` 参数，让调用方更精细地控制保留哪些标签。

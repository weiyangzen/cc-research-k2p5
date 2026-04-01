# crypto.ts 深度研究文档

## 场景与职责

`crypto.ts` 是 Claude Code CLI OAuth 模块的加密工具库，专门用于实现 OAuth 2.0 PKCE（Proof Key for Code Exchange）扩展所需的密码学功能。

### 核心职责
1. **Code Verifier 生成**: 生成符合 PKCE 规范的随机 code_verifier
2. **Code Challenge 生成**: 基于 code_verifier 生成 S256 哈希挑战
3. **State 生成**: 生成用于 CSRF 防护的随机 state 参数
4. **Base64URL 编码**: 提供 URL 安全的 Base64 编码实现

### 使用场景
- OAuth 授权流程初始化时生成 PKCE 参数
- 构建授权 URL 时提供 code_challenge
- 令牌交换时提供 code_verifier
- 防止 CSRF 攻击的 state 参数生成

---

## 功能点目的

### 1. PKCE 支持
PKCE（RFC 7636）是 OAuth 2.0 的扩展，用于保护授权码流程免受授权码拦截攻击：
- **Code Verifier**: 客户端生成的随机高熵字符串
- **Code Challenge**: Code Verifier 的 SHA256 哈希值
- **Code Challenge Method**: 固定为 "S256"

### 2. CSRF 防护
- **State 参数**: 随机生成的字符串，用于关联授权请求和回调
- **验证机制**: 回调时比对 state 与发送时的值

### 3. URL 安全编码
- **Base64URL**: 将标准 Base64 的 `+` 替换为 `-`，`/` 替换为 `_`，并移除 `=` 填充
- **用途**: 确保编码后的字符串可安全用于 URL 参数

---

## 具体技术实现

### 关键数据结构

```typescript
// 函数签名
function base64URLEncode(buffer: Buffer): string
function generateCodeVerifier(): string    // 返回 43 字符的 Base64URL 字符串
function generateCodeChallenge(verifier: string): string  // 返回 S256 哈希的 Base64URL
function generateState(): string           // 返回 43 字符的 Base64URL 字符串
```

### 核心算法

#### 1. Base64URL 编码
```
标准 Base64 -> Base64URL:
1. 将 '+' 替换为 '-'
2. 将 '/' 替换为 '_'
3. 移除末尾的 '=' 填充
```

#### 2. Code Verifier 生成
```
generateCodeVerifier():
1. 生成 32 字节（256 位）随机数 (randomBytes(32))
2. Base64URL 编码
3. 结果长度: 43 字符
```

#### 3. Code Challenge 生成（S256）
```
generateCodeChallenge(verifier):
1. 使用 SHA256 哈希 verifier
2. Base64URL 编码哈希结果
3. 返回 challenge
```

#### 4. State 生成
```
generateState():
1. 生成 32 字节（256 位）随机数 (randomBytes(32))
2. Base64URL 编码
3. 结果长度: 43 字符
```

### 关键代码路径

#### Base64URL 编码实现
```typescript
// 行 3-9
function base64URLEncode(buffer: Buffer): string {
  return buffer
    .toString('base64')
    .replace(/\+/g, '-')   // 替换 URL 不安全的字符
    .replace(/\//g, '_')   // 替换 URL 不安全的字符
    .replace(/=/g, '')     // 移除填充字符
}
```

#### Code Verifier 生成
```typescript
// 行 11-13
export function generateCodeVerifier(): string {
  return base64URLEncode(randomBytes(32))
  // 32 字节 = 256 位熵
  // Base64 编码后: 44 字符 - 1 个填充符 = 43 字符
}
```

#### Code Challenge 生成（S256）
```typescript
// 行 15-19
export function generateCodeChallenge(verifier: string): string {
  const hash = createHash('sha256')
  hash.update(verifier)
  return base64URLEncode(hash.digest())
  // SHA256 输出: 32 字节
  // Base64URL 编码后: 43 字符
}
```

#### State 生成
```typescript
// 行 21-23
export function generateState(): string {
  return base64URLEncode(randomBytes(32))
  // 与 code verifier 相同的熵级别
}
```

---

## 依赖与外部交互

### 直接依赖

| 模块 | 来源 | 用途 |
|------|------|------|
| createHash | Node.js crypto | SHA256 哈希计算 |
| randomBytes | Node.js crypto | 加密安全随机数生成 |

### 被调用方

| 调用方 | 路径 | 用途 |
|--------|------|------|
| OAuthService | ./index.ts | 生成 PKCE 参数和 state |

---

## 风险、边界与改进建议

### 安全风险

1. **随机数生成安全**
   - **当前实现**: 使用 Node.js 的 `crypto.randomBytes`，这是加密安全的
   - **风险**: 无已知风险，使用的是操作系统提供的 CSPRNG
   - **验证**: `randomBytes` 使用 OpenSSL 的 RAND_bytes 或系统等效实现

2. **熵级别**
   - **Code Verifier**: 256 位（32 字节）
   - **State**: 256 位（32 字节）
   - **符合规范**: PKCE RFC 7636 要求最小 256 位熵

3. **哈希算法**
   - **当前**: SHA256
   - **符合规范**: RFC 7636 要求支持 S256
   - **风险**: SHA256 目前无已知碰撞攻击风险

### 边界情况

1. **空输入处理**
   - `generateCodeChallenge('')` 会返回空字符串的 SHA256 哈希
   - 这是有效行为，但调用方应确保 verifier 非空

2. **字符编码**
   - `hash.update(verifier)` 默认使用 UTF-8 编码
   - 符合 RFC 7636 要求

3. **内存安全**
   - 敏感数据（verifier）在内存中以字符串形式存在
   - Node.js 的字符串不可变，可能被 GC 后仍残留在内存中

### 改进建议

1. **添加输入验证**
```typescript
// 建议添加
export function generateCodeChallenge(verifier: string): string {
  if (!verifier || verifier.length < 43) {
    throw new Error('Invalid code verifier: must be at least 43 characters')
  }
  const hash = createHash('sha256')
  hash.update(verifier)
  return base64URLEncode(hash.digest())
}
```

2. **使用 Buffer 进行敏感数据操作**
   - 考虑使用 `Buffer` 并在使用后手动清零
   - 但 JavaScript 的内存管理使这难以完全实现

3. **添加长度常量**
```typescript
// 建议添加
export const CODE_VERIFIER_LENGTH = 43
export const CODE_CHALLENGE_LENGTH = 43
export const STATE_LENGTH = 43
export const ENTROPY_BYTES = 32
```

4. **单元测试增强**
   - 验证 Base64URL 编码正确性（无 +/= 字符）
   - 验证输出长度
   - 验证随机性（统计测试）
   - 验证 S256 哈希值与已知测试向量匹配

### 标准合规性

| 要求 | RFC 7636 规范 | 实现 |
|------|--------------|------|
| Code Verifier 长度 | 43-128 字符 | 43 字符 ✓ |
| Code Verifier 字符集 | [A-Z] / [a-z] / [0-9] / "-" / "." / "_" / "~" | Base64URL 子集 ✓ |
| Code Challenge Method | plain 或 S256 | S256 ✓ |
| Code Challenge 长度 | 43 字符（S256） | 43 字符 ✓ |

### 测试要点

1. **编码正确性**: 验证 Base64URL 无 +/= 字符
2. **长度验证**: 验证所有输出长度为 43 字符
3. **随机性**: 验证多次调用生成不同值
4. **确定性**: 验证相同 verifier 生成相同 challenge
5. **RFC 测试向量**: 使用 RFC 7636 附录 B 的测试向量验证

### 参考文档

- [RFC 7636 - PKCE](https://tools.ietf.org/html/rfc7636)
- [OAuth 2.0 Security Best Current Practice](https://tools.ietf.org/html/draft-ietf-oauth-security-topics)

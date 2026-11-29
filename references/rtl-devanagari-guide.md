# RTL 与 Devanagari 排版指南

本文档说明 Gitrule 对右到左（RTL）语言和 Devanagari 脚本的处理方式，
供 ar-SA（阿拉伯语）和 hi-IN（印地语）维护者参考。

## 右到左语言（RTL）— ar-SA

### Unicode 双向算法

Markdown 渲染引擎通常遵循 Unicode Bidirectional Algorithm（UAX #9）。
Gitrule 不修改文本方向，但以下注意事项有助于避免渲染异常：

1. **混合方向内容**：当阿拉伯语文本与英文/数字混排时，
   渲染引擎会根据上下文自动决定方向。确保代码块使用 `arabic` 或
   `text` 语言标识，避免被误解析为 LTR。

2. **标点符号**：阿拉伯语标点（، ؛ ！）在 RTL 上下文中应紧接前文，
   不与空格混用。Gitrule 的断链检查不区分方向，但人工校对时应注意。

3. **链接目标**：`[查看](./locales/ar-SA/check.md)` 中的路径始终为
   从左到右（URL 编码），不受文档方向影响。

### 推荐实践

- 阿拉伯语文件使用 UTF-8 编码（Gitrule 强制要求）。
- 代码块语言标识使用 `arabic` 或 `text`，避免空围栏。
- 表格中的阿拉伯语数字（٠١٢٣）与拉丁数字（0123）混排时，
  Gitrule 的 `cross-table-columns` 检查会按列数比对，不受数字格式影响。

## Devanagari 脚本 — hi-IN

### Unicode 组合字符

Devanagari（天城文）使用大量 Unicode 组合字符（consonant + vowel sign）。
例如 "कि" = U+0915 (क) + U+093F (ि)。Gitrule 的文本处理按 Unicode
码点逐字符比较，因此：

1. **变体形式**：某些字体可能将组合字符渲染为预组字形（precomposed），
   但 Gitrule 比较的是码点序列，不受渲染影响。

2. **词干匹配**：印地语术语矩阵中未配置特殊词干（TERM_STEMS 仅含
   ru-RU 和 de-DE），因此 `termcheck` 对印地语使用严格全字匹配。
   如需支持变格，请在 `config.py` 的 `TERM_STEMS` 中追加条目。

3. **长度计算**：Devanagari 字符的视觉宽度与码点数量不成比例，
   Gitrule 不限制行宽或字符数，仅检查结构一致性。

### 推荐实践

- 印地语文件使用 UTF-8 编码（Gitrule 强制要求）。
- 代码块语言标识使用 `hindi` 或 `text`，避免空围栏。
- 术语矩阵中的印地语译名应使用标准 Unicode 码点，避免自定义组合。

## 跨语种一致性

Gitrule 的 `xcheck` 以 zh-CN 为参考，逐篇比对其他语言的结构：

- **标题**（heading）：H2 数量必须一致。
- **代码围栏**（fence）：开口/闭合配对数必须一致。
- **链接**（link）：站内 .md 链接数量必须一致。
- **有序/无序列表**（ordered/unordered）：列表项数量必须一致。
- **表格形状**（table）：行数和列数必须一致。
- **占位符**（placeholder）：集合内容必须一致。

RTL 和 Devanagari 文件在结构检查中与拉丁语系文件一视同仁，
唯一区别是 `termcheck` 对特定语言（ru-RU、de-DE）使用词干匹配。

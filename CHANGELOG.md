# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-10

### Changed (breaking)
- 全仓统一为单一 MIT 许可。`LICENSE规范` / `license-specification` 第 3 节改为「单一许可的文件布局」
- 第三方声明文件统一为 `THIRD-PARTY.md`；对应规范在中英两版中分别更名为 `THIRD-PARTY规范` / `third-party-specification.md`，交叉引用同步更新
- `THIRD-PARTY规范` 第 3 节改为「单一许可下的声明方式」
- `开源合规规范` 第 4 节「许可证兼容性」：删除两条按许可层判定的条目，改为按根 `LICENSE` 统一判定
- `存量项目对齐检查清单` F2 判定方法改为「比对根 `LICENSE` 与 THIRD-PARTY.md 声明」

### Removed
- 目录级许可路由、逐层 SPDX 表达式与逐层许可依据说明
- 规范中对 `LICENSE-MIT`、`COPYING` 作为可选布局的推荐（仅保留为反例说明）

## [Unreleased]

### Changed
- 语种范围收敛为简体中文与英文两套。删除 `locales/` 下 `zh-TW`、`ja-JP`、`ko-KR`、`fr-FR`、`de-DE`、`es-ES`、`pt-BR`、`ru-RU`、`ar-SA`、`hi-IN` 十个目录（690 个文件）
- `cli/config.py`：默认语种回落值改为 `zh-CN` / `en-US`；`TERM_STEMS` 清空（中英均无变格），机制保留
- 删除 `references/rtl-devanagari-guide.md`（仅服务阿拉伯语与印地语，这两种语言已移除）
- 术语矩阵收敛为两行；README 双语版的语言表、目录树、文档计数（138 篇 / 15489 行）同步更新

### Added
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` at the repository root — previously the README's chapter 18 only pointed at the templates under `locales/`, so the set had no self-compliant instance of its own three community files
- Core parsing unit tests (`cli/test_core.py`) covering `strip_code()`, `analyze_fences()`, and `local_md_links()` (P1-#2)
- CI Python version matrix: 3.8, 3.10, 3.12, 3.13 (P3-#16)
- `get_spec()`: Path traversal fix using `os.path.realpath()` to resolve symlinks before path comparison (P0-#3)
- `server/discover`: Replaced non-standard `_meta.io.modelcontextprotocol/serverInfo` with standard `serverInfo` field (P3-#8)
- Expert README: Filled all `[TODO]` placeholders with actual content (P3-#13)
- Cleaned `.workbuddy/tools/` development artifacts (P0-#22)

## [1.1.0] - 2024-XX-XX

### Added
- Chinese and English locales (zh-CN, en-US)
- MCP server with 7 tools: check, optimize, list_specs, get_spec, language_status, xcheck, termcheck
- Expert plugin package with Codebuddy integration

### Changed
- Initial release of Gitrule documentation quality assurance toolset

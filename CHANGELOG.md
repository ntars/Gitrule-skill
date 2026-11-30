# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` at the repository root — previously the README's chapter 18 only pointed at the templates under `locales/`, so the set had no self-compliant instance of its own three community files
- Core parsing unit tests (`cli/test_core.py`) covering `strip_code()`, `analyze_fences()`, and `local_md_links()` (P1-#2)
- CI Python version matrix: 3.8, 3.10, 3.12, 3.13 (P3-#16)

### Changed
- `get_spec()`: Path traversal fix using `os.path.realpath()` to resolve symlinks before path comparison (P0-#3)
- `server/discover`: Replaced non-standard `_meta.io.modelcontextprotocol/serverInfo` with standard `serverInfo` field (P3-#8)
- Expert README: Filled all `[TODO]` placeholders with actual content (P3-#13)
- Cleaned `.workbuddy/tools/` development artifacts (P0-#22)

## [1.1.0] - 2024-XX-XX

### Added
- 12 language locales (zh-CN, en-US, zh-TW, ja-JP, ko-KR, fr-FR, de-DE, es-ES, pt-BR, ru-RU, ar-SA, hi-IN)
- MCP server with 7 tools: check, optimize, list_specs, get_spec, language_status, xcheck, termcheck
- Expert plugin package with Codebuddy integration

### Changed
- Initial release of Gitrule documentation quality assurance toolset

<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# Language 1C (BSL) Changelog

## [Unreleased]

### Added

- Linked editing of the ranges the BSL Language Server links (e.g. a local variable's declaration and uses), available after turning it on in `Settings | Editor | General | Smart Keys | Language Servers`.

### Changed

- LSP4IJ updated from 0.20.1 to 0.30.1: more reliable pull diagnostics, formatting of documents without an open editor, asynchronous completion documentation, inlay hint settings in `Settings | Editor | Inlay Hints`, and fixes for UI freezes.

## [0.3.0] - 2026-07-08

### Added

- Syntax highlighting via a bundled TextMate grammar for BSL and its query language (SDBL).
- Automatic download of the BSL Language Server on first use, with a fallback to a configured external `bsl-language-server.jar`.
- Progress bar while the BSL Language Server release is downloaded, instead of an indefinite "starting" indicator.
- Settings for enabling the server, using an external jar and passing additional JVM options.
- Reporting of plugin errors to the GitHub issue tracker from the IDE error dialog.

### Changed

- Language features (diagnostics, completion, hover, go to definition, find usages, formatting, folding, structure view) are now provided by the [BSL Language Server](https://github.com/1c-syntax/bsl-language-server) through [LSP4IJ](https://github.com/redhat-developer/lsp4ij).
- Build migrated to the IntelliJ Platform Gradle Plugin 2.x, targeting IntelliJ Platform 2025.3+ and Java 21.

### Removed

- Legacy ANTLR-based parser, PSI, file types, syntax highlighter, commenter and brace matcher, replaced by the language server and TextMate grammar.

[Unreleased]: https://github.com/1c-syntax/intellij-language-1c-bsl/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/1c-syntax/intellij-language-1c-bsl/commits/v0.3.0

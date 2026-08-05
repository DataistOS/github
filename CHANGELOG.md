# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.0.html).

## [0.1.4] - 2026-08-05
### Fixed
- **Profile Path**: Moved organization profile `README.md` to `.github/profile/` to correctly comply with GitHub profile repository requirements.

## [0.1.0] - 2026-08-04
### Added
- **Workflows**: Initialized GitHub Actions production-ready CI/CD pipelines:
    - `ci-flutter.yml` for automated Flutter testing and analysis.
    - `ci-node.yml` for multi-version Node.js builds and linting.
    - `security-scan.yml` for automated CodeQL vulnerability checks.
    - `release-semantic.yml` for automated semantic release management.
- **Templates**: Added standardized Markdown templates for Pull Requests (`pull_request_template.md`), Bug Reports (`bug_report.md`), and Feature Requests (`feature_request.md`).
- **Linters & Configs**: Added shared `.editorconfig` settings and editor configuration guides under `.github/linters/`.
- **AI Guidelines**: Introduced `.github/AGENTS.md` to provide strict structural context and Google style guidelines for AI agents and automated tools.
- **Documentation**: Created project `README.md` outlining the multi-stack architecture and folder hierarchy.

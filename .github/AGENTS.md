<!-- ============================================================================== -->
<!-- AGENT GUIDELINES & INSTRUCTIONS (Google Style Guidelines)                      -->
<!-- ============================================================================== -->

# 🤖 AI Agent Instructions & Repository Guidelines

This document provides context, architectural rules, and coding standards for AI agents, automated bots, and developers working within this repository.

## 🎯 Repository Purpose
This repository serves as a centralized source of truth for standardized GitHub Actions workflows, contribution templates, and linter configurations across multiple tech stacks (**Flutter, Go, Python, and Node.js**).

## 📐 Core Engineering Rules
1. **Google Style Guidelines**: All code additions, documentation, and inline comments must strictly follow Google style standards.
2. **Comment-First / Self-Documenting Code**: Every configuration block, workflow step, and script must include clear English comments explaining *why* a decision was made.
3. **Multi-Stack Awareness**: Maintain compatibility across target environments (Ubuntu runners for CI, strict linting rules via `.editorconfig`).

## 🛠️ Workflow & Automation Scope
- **CI/CD Pipelines**: Located in `.github/workflows/` (Flutter, Node.js, Security, and Semantic Releases).
- **Templates**: Standardized issues and pull request structures under `.github/templates/`.
- **Linters**: Shared formatting rules defined in `.github/linters/`.

## ⚠️ Important Constraints for AI Agents
- Do not modify existing workflow triggers (`on: push`, `on: pull_request`) without explicit justification.
- Ensure all new YAML and Markdown files preserve the block-comment header structure used across this repository.
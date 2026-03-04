# Changelog

All notable changes to DevFlow Orchestrator are documented here.

---

## [1.0.0] - 2026-03-04

### Pipeline 3: Onboarding Accelerator

- Added `flows/onboarding-flow.yml` - orchestrates all 4 agents to produce a full onboarding package
- Added `agents/summary-agent.yml` - compiles all agent outputs into a GETTING_STARTED.md guide
- Added `agents/test-coverage-agent.yml` - finds untested code and writes unit tests
- Added `agents/doc-writer-agent.yml` - generates missing documentation across the codebase
- Added `agents/explorer-agent.yml` - maps the full repository structure and architecture

### Pipeline 2: Tech Debt Eliminator

- Added `flows/tech-debt-flow.yml` - orchestrates all 4 agents to scan, fix, and report on debt
- Added `agents/reporter-agent.yml` - compiles and posts a full tech debt report as a GitLab issue
- Added `agents/refactor-agent.yml` - applies safe, incremental fixes to prioritized debt items
- Added `agents/prioritizer-agent.yml` - ranks debt items by severity, frequency, and fix complexity
- Added `agents/debt-detector-agent.yml` - scans codebase for code smells, dead code, and outdated deps

### Pipeline 1: Issue-to-PR Autopilot

- Added `flows/issue-to-pr-flow.yml` - orchestrates all 4 agents in sequence from issue to merged MR
- Added `agents/pr-agent.yml` - opens a complete, human-ready merge request with full context
- Added `agents/test-writer-agent.yml` - generates unit tests for all new or modified code
- Added `agents/coder-agent.yml` - implements tasks from the Planner Agent as code commits
- Added `agents/planner-agent.yml` - reads a GitLab issue and breaks it into atomic implementation tasks

---

## [0.1.0] - 2026-03-04

### Initial Setup

- Added `agents/code-assistant.yml` - baseline code assistant agent
- Added `flows/code-review-flow.yml` - baseline automated code review flow
- Added `README.md` - full project documentation with architecture diagrams

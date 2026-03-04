# Changelog

All notable changes to DevFlow Orchestrator are documented here.

---

## [Unreleased]

### Pipeline 2: Tech Debt Eliminator (In Progress)

- Added `agents/reporter-agent.yml` - compiles and posts a full tech debt report as a GitLab issue
- Added `agents/refactor-agent.yml` - applies safe, incremental fixes to prioritized debt items
- Added `agents/prioritizer-agent.yml` - ranks debt items by severity, frequency, and fix complexity
- Added `agents/debt-detector-agent.yml` - scans codebase for code smells, dead code, and outdated deps

---

## [0.2.0] - 2026-03-04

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

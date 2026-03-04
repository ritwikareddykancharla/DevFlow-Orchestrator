# 🤖 DevFlow Orchestrator

> A multi-agent orchestration framework built on GitLab Duo Agent Platform that automates the full software development lifecycle — from issue to merged PR — with built-in code quality enforcement and onboarding acceleration.

---

## 🎯 The Problem

Every software team faces the same friction points daily:

- **Feature delivery is slow** — developers spend hours translating issues into code, tests, and PRs
- **Tech debt accumulates silently** — code smells, dead code, and outdated dependencies pile up unnoticed
- **Onboarding takes weeks** — new developers struggle to understand undocumented, untested codebases

DevFlow Orchestrator solves all three with a single trigger: assign an issue to the AI flow and watch the entire lifecycle execute autonomously.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📋 Issue-to-PR Autopilot | Reads an issue, plans tasks, writes code, tests, and opens a full MR |
| 🧹 Tech Debt Eliminator | Scans for code smells, ranks by impact, refactors, and reports |
| 🚀 Onboarding Accelerator | Maps the codebase, writes docs, fills test gaps, creates a getting-started guide |

---

## 🏗️ Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        TRIGGER                                  │
│          Assign @ai-devflow to an Issue or MR                   │
└─────────────────────────┬───────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   ORCHESTRATOR FLOW                             │
│                                                                 │
│  ┌─────────────┐                                                │
│  │   Planner   │  Reads issue → breaks into structured tasks    │
│  │    Agent    │                                                │
│  └──────┬──────┘                                                │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────┐                                                │
│  │    Coder    │  Implements each task as code commits          │
│  │    Agent    │                                                │
│  └──────┬──────┘                                                │
│         │                                                       │
│    ┌────┴────┬──────────────┐                                   │
│    │         │              │                                   │
│    ▼         ▼              ▼                                   │
│ ┌──────┐ ┌──────┐    ┌──────────┐                              │
│ │ Test │ │ Debt │    │   Doc    │                              │
│ │Agent │ │Squad │    │  Writer  │                              │
│ └──┬───┘ └──┬───┘    └────┬─────┘                              │
│    │        │             │                                     │
│    └────────┴─────────────┘                                     │
│                   │                                             │
│                   ▼                                             │
│           ┌──────────────┐                                      │
│           │   PR Agent   │  Opens MR with full summary          │
│           └──────────────┘                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 Pipeline 1: Issue-to-PR Autopilot

The core pipeline. Triggered when an issue is assigned to the AI flow. Delivers a complete, ready-to-review merge request.

```
 Issue Created / Assigned
         │
         ▼
 ┌───────────────┐
 │ Planner Agent │──► Reads issue description
 │               │    Identifies requirements
 │               │    Breaks into atomic tasks
 │               │    Posts task list as comment
 └───────┬───────┘
         │  task list
         ▼
 ┌───────────────┐
 │  Coder Agent  │──► Reads existing codebase
 │               │    Implements each task
 │               │    Commits changes to branch
 └───────┬───────┘
         │  changed files
         ▼
 ┌───────────────┐
 │  Test Agent   │──► Reads new code
 │               │    Generates unit tests
 │               │    Commits test files
 └───────┬───────┘
         │
         ▼
 ┌───────────────┐
 │   PR Agent    │──► Creates merge request
 │               │    Writes full description
 │               │    Links back to issue
 │               │    Adds review checklist
 └───────────────┘
```

### Agents

| Agent | Responsibility | Tools |
|---|---|---|
| **Planner** | Parse issue, decompose into tasks | `get_issue`, `create_issue_note` |
| **Coder** | Implement tasks as code | `read_file`, `list_repository_tree`, `create_file`, `update_file` |
| **Test Writer** | Generate unit tests for new code | `read_file`, `create_file` |
| **PR Agent** | Open MR with full context | `create_merge_request`, `create_note` |

---

## 🧹 Pipeline 2: Tech Debt Eliminator

Runs alongside the Coder Agent on changed files, and can also be triggered independently on any branch to clean up accumulated debt.

```
 Changed Files / Manual Trigger
         │
         ▼
 ┌─────────────────┐
 │ Detector Agent  │──► Scans for code smells
 │                 │    Finds dead code
 │                 │    Checks outdated deps
 │                 │    Flags security anti-patterns
 └────────┬────────┘
          │  debt inventory
          ▼
 ┌─────────────────┐
 │Prioritizer Agent│──► Scores each item by:
 │                 │    - Severity
 │                 │    - Frequency
 │                 │    - Fix complexity
 │                 │    Produces ranked list
 └────────┬────────┘
          │  ranked debt
          ▼
 ┌─────────────────┐
 │ Refactor Agent  │──► Applies fixes incrementally
 │                 │    One commit per fix
 │                 │    Skips risky changes
 └────────┬────────┘
          │
          ▼
 ┌─────────────────┐
 │ Reporter Agent  │──► Posts summary issue
 │                 │    Lists what was fixed
 │                 │    Lists what was skipped
 │                 │    Suggests manual follow-ups
 └─────────────────┘
```

### Agents

| Agent | Responsibility | Tools |
|---|---|---|
| **Detector** | Scan codebase for debt | `read_file`, `read_files`, `list_repository_tree` |
| **Prioritizer** | Rank debt by impact | `read_file` |
| **Refactor** | Apply safe fixes | `read_file`, `update_file` |
| **Reporter** | Post summary issue | `create_issue`, `create_issue_note` |

---

## 🚀 Pipeline 3: Onboarding Accelerator

Triggered manually or on a schedule. Produces a complete onboarding package for new developers joining the project.

```
 Manual Trigger / Schedule
         │
         ▼
 ┌──────────────────┐
 │ Explorer Agent   │──► Walks repository tree
 │                  │    Maps modules and layers
 │                  │    Identifies entry points
 │                  │    Understands dependencies
 └────────┬─────────┘
          │  codebase map
          ▼
 ┌──────────────────┐
 │  Doc Writer      │──► Finds undocumented files
 │  Agent           │    Generates inline docs
 │                  │    Writes module READMEs
 │                  │    Updates existing docs
 └────────┬─────────┘
          │
          ├──────────────────────────┐
          ▼                          ▼
 ┌──────────────────┐      ┌──────────────────┐
 │ Test Coverage    │      │  Summary Agent   │
 │ Agent            │      │                  │
 │                  │      │ Creates a         │
 │ Finds untested   │      │ "Getting Started" │
 │ code paths       │      │ guide with:       │
 │ Writes tests     │      │ - Architecture   │
 │ Commits them     │      │ - Setup steps    │
 └──────────────────┘      │ - Key concepts   │
                           │ - Where to start │
                           └──────────────────┘
```

### Agents

| Agent | Responsibility | Tools |
|---|---|---|
| **Explorer** | Map repo structure and architecture | `list_repository_tree`, `read_file`, `read_files` |
| **Doc Writer** | Generate missing documentation | `read_file`, `create_file`, `update_file` |
| **Test Coverage** | Find untested code, write tests | `read_file`, `list_repository_tree`, `create_file` |
| **Summary** | Create getting-started guide | `create_file`, `create_issue` |

---

## 🔗 How the Pipelines Connect

```
                    ┌─────────────────────────────┐
                    │     DevFlow Orchestrator     │
                    └──────────────┬──────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
          ▼                        ▼                        ▼
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│  Issue-to-PR     │   │  Tech Debt       │   │  Onboarding      │
│  Autopilot       │   │  Eliminator      │   │  Accelerator     │
│                  │   │                  │   │                  │
│  Planner         │   │  Detector        │   │  Explorer        │
│  Coder      ─────┼──►│  Prioritizer     │   │  Doc Writer      │
│  Test Writer     │   │  Refactor        │   │  Test Coverage   │
│  PR Agent        │   │  Reporter        │   │  Summary         │
└──────────────────┘   └──────────────────┘   └──────────────────┘
         │                      │                       │
         └──────────────────────┴───────────────────────┘
                                │
                                ▼
                    ┌─────────────────────┐
                    │   Merged, Tested,   │
                    │   Documented Code   │
                    └─────────────────────┘
```

The **Coder Agent** from Pipeline 1 feeds directly into the **Debt Eliminator** — every new feature is automatically scanned and cleaned before the PR is opened.

---

## 🚦 Triggers

| Trigger | Pipeline Activated |
|---|---|
| Assign `@ai-devflow` to an issue | Issue-to-PR Autopilot |
| Mention `@ai-devflow` in an MR comment | Tech Debt Eliminator on changed files |
| Mention `@ai-devflow` in any issue with `onboard` | Onboarding Accelerator |
| CI schedule (weekly) | Full Tech Debt scan on default branch |

---

## 📁 Project Structure

```
.
├── agents/
│   ├── planner-agent.yml          # Issue decomposition
│   ├── coder-agent.yml            # Code implementation
│   ├── test-writer-agent.yml      # Unit test generation
│   ├── pr-agent.yml               # MR creation
│   ├── debt-detector-agent.yml    # Code smell detection
│   ├── prioritizer-agent.yml      # Debt ranking
│   ├── refactor-agent.yml         # Incremental fixes
│   ├── reporter-agent.yml         # Summary reporting
│   ├── explorer-agent.yml         # Codebase mapping
│   ├── doc-writer-agent.yml       # Documentation generation
│   ├── test-coverage-agent.yml    # Test gap filling
│   └── summary-agent.yml         # Getting started guide
├── flows/
│   ├── issue-to-pr-flow.yml       # Pipeline 1 orchestration
│   ├── tech-debt-flow.yml         # Pipeline 2 orchestration
│   └── onboarding-flow.yml        # Pipeline 3 orchestration
├── .gitlab-ci.yml
└── README.md
```

---

## 🛠️ Tech Stack

- **GitLab Duo Agent Platform** — agent and flow runtime
- **GitLab Duo Flows** — multi-agent orchestration
- **GitLab CI/CD** — pipeline validation and scheduling
- **GitLab APIs** — issues, MRs, repository operations

---

## 🚀 Getting Started

### Prerequisites

- GitLab account with Duo Agent Platform access
- Default GitLab Duo namespace set to `GitLab AI Hackathon`

### Setup

1. **Clone the repo**
   ```bash
   git clone https://gitlab.com/gitlab-ai-hackathon/participants/34607690.git
   cd 34607690
   ```

2. **Configure your flow** — edit the YAML files in `flows/` with your project details

3. **Commit and tag** to publish to the catalog
   ```bash
   git add .
   git commit -m "feat: configure DevFlow Orchestrator"
   git tag v1.0.0
   git push origin main --tags
   ```

4. **Trigger the flow** — assign `@ai-devflow` to any issue in your project

---

## 🗺️ Roadmap

- [x] Code Assistant Agent (baseline)
- [x] Code Review Flow (baseline)
- [ ] Issue-to-PR Autopilot flow
- [ ] Tech Debt Eliminator flow
- [ ] Onboarding Accelerator flow
- [ ] Cross-pipeline orchestration
- [ ] Scheduled debt scanning via CI

---

## 📚 Resources

- [GitLab Duo Agent Platform Docs](https://docs.gitlab.com/user/duo_agent_platform/agents/)
- [GitLab Duo Flows Docs](https://docs.gitlab.com/user/duo_agent_platform/flows/)
- [Flow Schema Documentation](https://gitlab.com/gitlab-org/modelops/applied-ml/code-suggestions/ai-assist/-/blob/main/docs/flow_registry/v1.md)
- [Available Agent Tools](https://docs.gitlab.com/user/duo_agent_platform/agents/tools/)
- [GitLab Prompt Library](https://about.gitlab.com/gitlab-duo/prompt-library/)

---

## 👤 Author

[@ritwikareddykancharla](https://gitlab.com/ritwikareddykancharla) — GitLab AI Hackathon 2026

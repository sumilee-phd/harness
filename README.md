<p align="center">
  <img src="harness_banner.png" alt="Harness Banner" width="600">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.1-brightgreen.svg" alt="Version">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-purple.svg" alt="Claude Code Plugin">
  <img src="https://img.shields.io/badge/Patterns-6_Architectures-orange.svg" alt="6 Architecture Patterns">
  <img src="https://img.shields.io/badge/Mode-Agent_Teams-green.svg" alt="Agent Teams">
  <a href="https://github.com/revfactory/harness/stargazers"><img src="https://img.shields.io/github/stars/revfactory/harness?style=social" alt="GitHub Stars"></a>
</p>

# Harness

**Agent Team & Skill Architect** — Claude Code Plugin

[English](README.md) | [한국어](README_KO.md)

A meta-skill that designs domain-specific agent teams, defines specialized agents, and generates the skills they use.

## Overview

Harness is an architecture tool that leverages Claude Code's agent team system to decompose complex tasks into coordinated specialist agent teams. Say "configure harness" and it automatically generates agent definitions (`.claude/agents/`) and skills (`.claude/skills/`) suited to your domain.

## Core Features

- **Agent Team Design** — 6 architecture patterns: Pipeline, Fan-out/Fan-in, Expert Pool, Producer-Reviewer, Supervisor, Hierarchical Delegation
- **Skill Generation** — Auto-generates skills using Progressive Disclosure pattern for efficient context management
- **Orchestration** — Includes data transfer between agents, error handling, and team coordination protocols
- **Validation** — Trigger validation, dry-run tests, With-skill vs Without-skill comparison tests

## Workflow

```
Phase 1: Domain Analysis
    ↓
Phase 2: Team Architecture Design (Agent Team vs Sub-agent)
    ↓
Phase 3: Agent Definition Generation (.claude/agents/)
    ↓
Phase 4: Skill Generation (.claude/skills/)
    ↓
Phase 5: Integration & Orchestration
    ↓
Phase 6: Validation & Testing
```

## Installation

### Via Marketplace

```shell
/plugin marketplace add revfactory/harness
/plugin install harness@harness
```

### Direct Global Skill Install

```shell
cp -r skills/harness ~/.claude/skills/harness
```

## Plugin Structure

```
harness/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── harness/
│       ├── SKILL.md
│       └── references/
│           ├── agent-design-patterns.md
│           ├── orchestrator-template.md
│           ├── team-examples.md
│           ├── skill-writing-guide.md
│           ├── skill-testing-guide.md
│           └── qa-agent-guide.md
└── README.md
```

## Usage

Trigger in Claude Code:

```
Configure harness
Design harness
Build an agent team for this project
```

## Architecture Patterns

| Pattern | Description |
|---------|-------------|
| Pipeline | Sequential dependent tasks |
| Fan-out/Fan-in | Parallel independent tasks |
| Expert Pool | Context-dependent selection |
| Producer-Reviewer | Generation with quality gates |
| Supervisor | Central dynamic distribution |
| Hierarchical Delegation | Top-down recursive assignment |

## Research: A/B Testing Results

| Metric | Without Harness | With Harness | Improvement |
|--------|:-:|:-:|:-:|
| Avg Quality Score | 49.5 | 79.3 | **+60%** |
| Win Rate | — | — | **100%** (15/15) |
| Output Variance | — | — | **-32%** |

## Requirements

- [Agent Teams feature enabled](https://code.claude.com/docs/en/agent-teams): `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

## License

Apache 2.0

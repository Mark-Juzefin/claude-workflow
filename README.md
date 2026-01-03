# Feature Workflow Plugin for Claude Code

A structured feature development workflow with planning phases, status tracking, and PR generation.

## What's Included

| Component | Description |
|-----------|-------------|
| **Hooks** | Session start status display, plan location validation |
| **Commands** | `/new-feature`, `/feature-status`, `/pr-summary` |
| **Rules** | Feature planning conventions |

## Installation

### Step 1: Add marketplace

```bash
/plugin marketplace add github:YOUR_USERNAME/claude-workflow
```

### Step 2: Install plugin

```bash
/plugin install feature-workflow@mark-plugins
```

### Step 3: Setup project structure

Create the required folders:

```bash
mkdir -p docs/features
touch docs/roadmap.md
```

### Step 4: Update your CLAUDE.md

Add the workflow sections from `templates/workflow-sections.md` to your project's CLAUDE.md.

Minimum required:

```markdown
## Current Focus

**Active feature:** [docs/features/001-your-feature/](docs/features/001-your-feature/)

Full roadmap: [docs/roadmap.md](docs/roadmap.md)
```

## Usage

### Create a new feature

```bash
/new-feature api-caching "Add Redis caching layer for API responses"
```

### Check feature status

```bash
/feature-status
```

### Generate PR summary

```bash
/pr-summary
```

## How It Works

1. **Session Start Hook** - Shows current feature and subtask status
2. **Plan Validation Hook** - Ensures plan files are saved in correct location
3. **Feature Workflow** - Plan first, then implement with tracked progress

## File Structure

```
docs/features/
├── 001-first-feature/
│   ├── README.md           # Status, overview, task checkboxes
│   ├── plan-subtask-1.md   # Detailed plan for subtask 1
│   └── plan-subtask-2.md   # Detailed plan for subtask 2
├── 002-second-feature/
│   └── README.md
└── ...
```

## Author

Mark Juzefin

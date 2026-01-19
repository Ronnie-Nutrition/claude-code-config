# Claude Code Configuration

Personal Claude Code skills and commands for streamlined iOS app development workflow.

## Structure

```
claude-code-config/
├── ai-dev-tasks/          # Skill workflow files
│   ├── create-prd.md
│   ├── generate-tasks.md
│   ├── process-task-list.md
│   └── ios-app-store-submission.md
├── commands/              # Claude Code slash commands
│   ├── create-prd.md
│   ├── generate-tasks.md
│   ├── process-task-list.md
│   └── ios-app-store-submission.md
└── README.md
```

## Available Commands

| Command | Description |
|---------|-------------|
| `/create-prd` | Create a Product Requirements Document for a new feature |
| `/generate-tasks` | Generate a task list from an existing PRD |
| `/process-task-list` | Work through tasks one at a time with verification |
| `/ios-app-store-submission` | Complete iOS App Store submission checklist |

## Installation

### 1. Clone this repo
```bash
git clone https://github.com/Ronnie-Nutrition/claude-code-config.git ~/claude-code-config
```

### 2. Set up symlinks

**For ai-dev-tasks (project-level or global):**
```bash
# Option A: Copy to your project
cp -r ~/claude-code-config/ai-dev-tasks /path/to/your/project/

# Option B: Symlink globally
ln -s ~/claude-code-config/ai-dev-tasks ~/ai-dev-tasks
```

**For commands (user-level):**
```bash
# Create .claude/commands if it doesn't exist
mkdir -p ~/.claude/commands

# Copy or symlink commands
cp ~/claude-code-config/commands/*.md ~/.claude/commands/
# OR
ln -s ~/claude-code-config/commands/*.md ~/.claude/commands/
```

### 3. Restart Claude Code
```bash
# Exit current session
/exit

# Relaunch Claude Code
claude
```

## Workflow

### Building a New iOS App

1. **Create PRD:** `/create-prd` - Define what you're building
2. **Generate Tasks:** `/generate-tasks` - Break PRD into actionable tasks
3. **Implement:** `/process-task-list` - Work through tasks with AI assistance
4. **Submit:** `/ios-app-store-submission` - Complete App Store submission

## Credits

- PRD/Task workflow based on [snarktank/ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)
- iOS App Store submission checklist - custom addition

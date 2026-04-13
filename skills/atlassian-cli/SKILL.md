---
name: atlassian-cli
description: >
  How to use the official Atlassian CLI (`acli`) to interact with Jira from the terminal.
  Use this skill whenever the user wants to create, view, update, transition, or search Jira
  issues/work items via the command line, run JQL queries, manage sprints or boards, or
  automate Jira workflows in scripts or CI pipelines. Also trigger when the user asks about
  `acli`, `atlassian cli`, or wants to do anything Jira-related without opening a browser.
---

# Atlassian CLI (`acli`) — Jira from the Terminal

The official Atlassian CLI. Binary name: `acli`. All Jira commands follow the pattern:

```
acli jira <resource> <action> [flags]
```

---

## Installation

```bash
# macOS (recommended)
brew tap atlassian/homebrew-acli
brew install acli

# Verify
acli --version
```

For Linux/Windows, see: https://developer.atlassian.com/cloud/acli/guides/introduction/

---

## Authentication

**Interactive (OAuth — easiest):**
```bash
acli jira auth login --web
# Opens browser → select your site → approve
```

**API token (good for scripts/CI):**
```bash
echo "$JIRA_API_TOKEN" | acli jira auth login \
  --site "yoursite.atlassian.net" \
  --email "you@example.com" \
  --token
```

Generate an API token at: https://id.atlassian.com/manage-profile/security/api-tokens

**Check auth status:**
```bash
acli jira auth status
```

**Switch sites:**
```bash
acli jira auth switch
```

---

## Work Items (Issues)

Work items are what Jira calls issues. The resource is `workitem`.

### View a work item
```bash
acli jira workitem view PROJECT-123
```

### Search with JQL
```bash
acli jira workitem search --jql 'project = MYPROJ AND status = "In Progress" AND assignee = currentUser()'
acli jira workitem search --jql 'sprint in openSprints() AND priority = High' --limit 20
```

### Create a work item
```bash
acli jira workitem create \
  --summary "Fix login timeout bug" \
  --project "MYPROJ" \
  --type "Bug" \
  --priority "High" \
  --assignee "user@example.com"
```

### Edit a work item
```bash
# Single issue
acli jira workitem edit --key PROJECT-123 --summary "Updated title"

# Bulk edit (comma-separated keys)
acli jira workitem edit --key "PROJECT-123,PROJECT-124" --priority "Critical"

# Bulk edit via JQL
acli jira workitem edit --jql 'project = MYPROJ AND fixVersion = "2.0"' --label "release-2.0"
```

### Transition (change status)
```bash
acli jira workitem transition --key PROJECT-123 --status "In Progress"
acli jira workitem transition --key PROJECT-123 --status "Done"
```

### Add a comment
```bash
acli jira workitem comment create --key PROJECT-123 --body "Fixed in commit abc123"

# List comments
acli jira workitem comment list --key PROJECT-123
```

### Assign
```bash
acli jira workitem assign --key PROJECT-123 --assignee "user@example.com"
acli jira workitem assign --key PROJECT-123 --assignee "@me"   # self-assign
acli jira workitem assign --key PROJECT-123 --remove-assignee  # unassign
```

### Clone
```bash
acli jira workitem clone PROJECT-123
```

---

## Projects

```bash
# List all accessible projects
acli jira project list

# View a specific project
acli jira project view --key MYPROJ
```

---

## Sprints

```bash
# List sprints for a board
acli jira sprint list --board-id 42

# View a sprint
acli jira sprint view --id 101
```

---

## Boards

```bash
# List all boards
acli jira board list

# View a board
acli jira board view --id 42
```

---

## Output Formats

All commands support `--json` and `--csv` for scripting:

```bash
# JSON output (pipe to jq for filtering)
acli jira workitem search --jql 'project = MYPROJ' --json | jq '.[].key'

# CSV output (redirect to file)
acli jira workitem search --jql 'assignee = currentUser()' --csv > my-issues.csv

# Limit results
acli jira workitem search --jql 'project = MYPROJ' --limit 50
```

---

## Useful Flags

| Flag | Purpose |
|------|---------|
| `--yes` | Skip confirmation prompts (great for scripts) |
| `--json` | JSON output |
| `--csv` | CSV output |
| `--limit N` | Max results (default varies) |
| `--jql '...'` | JQL filter for bulk operations |
| `--from-json` | Load input from a JSON file |

---

## CI / Automation Pattern

```bash
# In CI, authenticate with a bot token stored as a secret
echo "$BOT_JIRA_TOKEN" | acli jira auth login \
  --site "yoursite.atlassian.net" \
  --email "ci-bot@yourcompany.com" \
  --token

# Then use --yes to skip interactive prompts
acli jira workitem transition --key "$JIRA_TICKET" --status "Done" --yes
```

---

## Common JQL Patterns

```
# My open issues
assignee = currentUser() AND status != Done

# Issues in current sprint
sprint in openSprints()

# Recently updated
updated >= -7d

# By label
labels = "backend"

# Unassigned bugs
issuetype = Bug AND assignee is EMPTY

# Combine
project = MYPROJ AND sprint in openSprints() AND status = "To Do" ORDER BY priority DESC
```

---

## Shell Autocompletion

```bash
# zsh
acli completion zsh > "${fpath[1]}/_acli"

# bash
acli completion bash > /etc/bash_completion.d/acli
```

Full guide: https://developer.atlassian.com/cloud/acli/guides/enable-shell-autocomplete/

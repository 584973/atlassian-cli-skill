# atlassian-cli

A Claude Code skill for using the [official Atlassian CLI (`acli`)](https://developer.atlassian.com/cloud/acli/guides/introduction/) to interact with Jira from the terminal.

## What it does

Helps you create, view, update, transition, and search Jira work items without leaving the terminal. Covers:

- Installation and authentication (OAuth + API token)
- Work items: view, create, edit, transition, comment, assign, clone
- Search with JQL
- Projects, sprints, boards
- JSON/CSV output for scripting
- CI/automation patterns
- Common JQL patterns

## Installation

```bash
/plugin install atlassian-cli@<marketplace>
```

Or manually: clone this repo into `~/.claude/skills/atlassian-cli/`.

## Prerequisites

```bash
brew tap atlassian/homebrew-acli
brew install acli
acli jira auth login --web
```

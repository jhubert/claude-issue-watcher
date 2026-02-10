# claude-issue-watcher

Polls a GitHub repo for issues assigned to a specific user/bot and processes them with [Claude Code](https://claude.com/claude-code). Each issue gets its own git branch, a Claude-generated implementation, and a pull request.

## How it works

1. Checks for open issues assigned to the configured `ASSIGNEE`
2. Skips any previously processed issues
3. For each new issue:
   - Creates a branch from `origin/main` in a dedicated git worktree
   - Comments on the issue ("Working on this...")
   - Runs `claude -p` with the issue details
   - If changes were made: pushes the branch, creates a PR, links it on the issue
   - If no changes: comments that a human should look
   - Unassigns the bot from the issue

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`claude` CLI)
- [GitHub CLI](https://cli.github.com/) (`gh`) — authenticated
- `jq`
- `git`
- A GitHub personal access token (for the systemd environment)

## Quick start

```bash
git clone <repo-url> /path/to/claude-issue-watcher
cd /path/to/claude-issue-watcher
./install
```

Then:

1. Edit `~/.claude-issue-watcher/config` with your project values
2. Edit `~/.claude-issue-watcher/env` and set `GITHUB_TOKEN`
3. Enable the timer:

```bash
systemctl --user enable --now claude-issue-watcher.timer
```

## Config reference

Edit `~/.claude-issue-watcher/config`:

| Variable | Required | Description |
|---|---|---|
| `REPO` | Yes | GitHub repo in `owner/repo` format |
| `ASSIGNEE` | Yes | GitHub username to watch for assigned issues |
| `PROJECT_ROOT` | Yes | Absolute path to the main git repository |
| `WORKTREE_PATH` | Yes | Absolute path for the git worktree (created automatically) |
| `WORKTREE_BRANCH` | Yes | Local branch name for the worktree base |
| `CLAUDE_MAX_TURNS` | No | Max agentic turns per issue (default: 50) |
| `CLAUDE_MAX_BUDGET_USD` | No | Max budget in USD per issue (default: 5) |

## Monitoring

```bash
# Timer status
systemctl --user status claude-issue-watcher.timer

# Last run status
systemctl --user status claude-issue-watcher.service

# Last run logs
journalctl --user -u claude-issue-watcher.service -n 50

# Full logs for a specific issue
ls ~/.claude-issue-watcher/logs/
```

## Reprocessing an issue

Remove the issue number from the processed list, then re-assign the bot:

```bash
# Remove issue 42 from processed list
sed -i '/^42$/d' ~/.claude-issue-watcher/processed

# Re-assign (triggers processing on next poll)
gh issue edit 42 --repo owner/repo --add-assignee bot-username
```

Or trigger immediately:

```bash
systemctl --user start claude-issue-watcher.service
```

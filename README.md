# 🐙 GitHub Enhanced Skill

Advanced GitHub CLI wrapper with agent-friendly features for OpenClaw/Clawd.

[![SecureSkills Verified](https://img.shields.io/badge/SecureSkills-Verified-success)](https://secureskills.io/skills/github-enhanced)
[![Trust Score](https://img.shields.io/badge/Trust%20Score-8.5%2F10-blue)](https://secureskills.io/skills/github-enhanced)

## ✨ Features

- **Smart Repository Detection** — Auto-detects repo from git remote
- **PR Management** — View PRs, check merge readiness, review status
- **CI/CD Insights** — Workflow runs, check status, failure analysis
- **Issue Tracking** — List, search, and view issue details
- **Release Management** — View and manage releases
- **Repository Analytics** — Contributors, activity reports, stats
- **Code Search** — Search across GitHub code and repositories
- **Beautiful Output** — Colorized, formatted for readability

## 📦 Installation

### Prerequisites
- Node.js 18+
- GitHub CLI (`gh`) installed and authenticated

### Install

```bash
git clone https://github.com/sincere-arjun/github-enhanced-skill.git
cd github-enhanced-skill
npm link
```

Or use directly:
```bash
node gh-enhanced.js <command>
```

### GitHub CLI Setup

```bash
# Install gh CLI (if not already)
brew install gh        # macOS
apt install gh         # Ubuntu/Debian

# Authenticate
gh auth login
```

## 🚀 Usage

### Repository Information
```bash
gh-enhanced repo                     # Current repo info
gh-enhanced repo:stats owner/repo    # Any repo stats
```

### Pull Requests
```bash
gh-enhanced prs                      # List open PRs
gh-enhanced prs closed               # List closed PRs
gh-enhanced pr 42                    # Show PR #42 details
gh-enhanced pr:ready 42              # Check if PR is mergeable
gh-enhanced checks 42                # Show PR check status
```

### Issues
```bash
gh-enhanced issues                   # List open issues
gh-enhanced issues all               # All issues
gh-enhanced issue 15                 # Show issue details
gh-enhanced issue:search "bug"       # Search issues
```

### Workflows & CI
```bash
gh-enhanced runs                     # Recent workflow runs
gh-enhanced runs 20                  # Last 20 runs
gh-enhanced run 1234567890           # Show run details
gh-enhanced run:failed               # Latest failed run
gh-enhanced checks 42                # PR check status
```

### Releases
```bash
gh-enhanced releases                 # List releases
gh-enhanced release:latest           # Show latest release
```

### Activity & Analytics
```bash
gh-enhanced contributors             # Top contributors
gh-enhanced activity                 # Activity last 7 days
gh-enhanced activity 14              # Activity last 14 days
```

### Search
```bash
gh-enhanced search:code "function"   # Search code
gh-enhanced search:repos "react"     # Search repositories
```

### Shortcuts
```bash
gh-enhanced open                     # Open repo in browser
gh-enhanced open:pr 42               # Open PR in browser
gh-enhanced open:issue 15            # Open issue in browser
```

## 🔧 Options

Use `--repo owner/repo` to target any repository:
```bash
gh-enhanced prs open --repo facebook/react
gh-enhanced repo:stats microsoft/vscode
```

## 🛡️ Security

This skill:
- ✅ Uses official `gh` CLI (GitHub-verified)
- ✅ No external dependencies (only Node.js built-ins)
- ✅ No credential storage (relies on `gh auth`)
- ✅ Read-only by default (for modifications, uses `gh` commands)
- ✅ Scoped filesystem access (only `~/.config/gh` if needed)

**Trust Score: 8.5/10**
- Points: Official GitHub tool, zero dependencies, no credential storage
- Risk: High (can modify repositories, create releases)
- Recommendation: Use read-only commands for daily operations

## 📝 Requirements

| Requirement | Details |
|-------------|---------|
| **Binary** | `gh` CLI installed and authenticated |
| **Network** | GitHub API access |
| **Filesystem** | Read access to git repositories |
| **Permissions** | Read + Write for repo operations |

## 🔗 Links

- [SecureSkills Page](https://secureskills.io/skills/github-enhanced)
- [GitHub CLI Docs](https://cli.github.com/)
- [Report Issues](https://github.com/sincere-arjun/github-enhanced-skill/issues)

---

*Verified by [SecureSkills.io](https://secureskills.io) — Trusted tools for AI agents*

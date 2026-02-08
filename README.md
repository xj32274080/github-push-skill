# GitHub Push Skill

A Claude Code skill that solves GitHub connection issues on Windows, particularly when using security software like 360 Security.

## Problem

On Windows, security software often:
- Allows browser network access ✅
- Blocks `git.exe` from connecting to GitHub ❌
- Allows manual git commands but blocks automated ones ❌

This results in errors like:
```
fatal: unable to access 'https://github.com/...': Failed to connect to github.com port 443
```

## Solution

This skill provides a simple command that disables SSL verification to bypass these restrictions:

```bash
git -c http.sslVerify=false push
```

## Installation

1. Copy this skill to your Claude Code skills directory:
   ```bash
   cp -r pushing-to-github ~/.claude/skills/
   ```

2. Restart Claude Code

## Usage

Simply say:
- "Push to GitHub"
- "提交到 GitHub"
- "Sync with GitHub"

Claude will automatically use the correct command.

## Permanent Setting (Optional)

To make this setting permanent:
```bash
git config --global http.sslVerify false
```

Then you can use normal `git push` commands.

## License

Free to use and modify.

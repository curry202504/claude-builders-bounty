# SafeGuard Hook

Claude Code `PreToolUse` hook that blocks destructive bash commands before they execute.

## Install (2 commands)

```bash
mkdir -p ~/.claude/hooks && cp pre-tool-use ~/.claude/hooks/ && chmod +x ~/.claude/hooks/pre-tool-use
cp settings.json ~/.claude/settings.json
```

Restart Claude Code (or start a new session) so `~/.claude/settings.json` is loaded.

## What it blocks

| Pattern | Why |
|---------|-----|
| `rm -rf` / `rm --recursive --force` | Recursive force delete |
| `DROP TABLE` | SQL table destruction |
| `git push --force` / `git push -f` | Rewrites remote history |
| `TRUNCATE` | SQL table truncation |
| `DELETE FROM ...` (without `WHERE`) | Unconditional SQL row deletion |

## Blocked log

Every blocked attempt is appended to `~/.claude/hooks/blocked.log` with timestamp, command, project path, and reason:

```
[2026-06-06T12:34:56Z] Command: rm -rf /tmp/build | Project: /home/user/project | Reason: Recursive force delete (rm -rf)
```

## Tests

```bash
python3 -m unittest discover -s tests -v
```

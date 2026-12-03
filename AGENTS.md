# Git identity

When Codex creates a Git commit in this repository, use `Codex <codex@example.invalid>` as both author and committer. Set the identity on the commit command:

```bash
GIT_AUTHOR_NAME=Codex GIT_AUTHOR_EMAIL=codex@example.invalid \
GIT_COMMITTER_NAME=Codex GIT_COMMITTER_EMAIL=codex@example.invalid \
git commit -m "Describe the change"
```

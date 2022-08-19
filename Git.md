## Squash
Squash into last commit.
```bash
git commit --amend
```

Squash the last x commits.
```bash
git rebase -i HEAD~x
```

## Save your changes for later
Tracked files

```bash
git stash
```

Tracked files and untracked files

```bash
git stash -u
```

Reapply your latest stash after git pull:
```bash
git stash pop
```

# Basic Git Commands

Git provides several commands that help developers manage and track changes in their projects.

- `git status` shows the current state of the working directory and identifies modified, staged, and untracked files.
- `git add` stages changes so they can be included in the next commit.
- `git commit` saves staged changes to the local repository with a descriptive message.
- `git log --oneline` displays the commit history in a compact format.
- `git diff` shows the differences between changes in files.

## Example Commands

```bash
git status
git add docs/basic-commands.md
```

## Additional Example

To view the differences between changes in a file and the previous commit, use:

```bash
git diff HEAD~1
```
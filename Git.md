# Git

When the folder is in a Git repository, the Explorer marks changed files (`M`, `A`, `?`...) and the folders that hold them, its bottom border shows the branch and how many files changed, and editors mark changed lines in their gutter.

- **Git > Changes** lists the staged, changed and untracked files with the diff of the one under the bar (S: side by side or unified). Space stages or unstages, Enter opens the file, Ctrl+K commits.
- **Commit** asks for a message: Ctrl+Enter or Ctrl+J commits, Esc cancels.
- **History** shows the commits with their graph and details; Enter shows a commit's diff.
- **Diff of the file** and **File history** work on the file being edited.
- What git says while committing goes to the **Git** window along the bottom (its last 2,000 lines).

The state is read again after saves, after every Git action and every few seconds. Turbodoo never discards changes, amends, switches, merges or deletes branches, stashes, or talks to a remote; Git never prompts on its terminal.

![Git > Changes](images/git-changes.png)

![Git > Commit](images/git-commit.png)

![Git > History](images/git-history.png)

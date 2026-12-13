# Project Management with Git (1BCSL307A) - Lab Commands

## 1. Setting Up and Basic Commands
```bash
git init
git add hello.txt
git commit -m "Add hello.txt"
```

## 2. Creating and Managing Branches
```bash
git branch feature-branch
git checkout feature-branch
git checkout master
git merge feature-branch
```

## 3. Stash, Switch Branches, Apply
```bash
git stash
git checkout other-branch
git stash apply
```

## 4. Clone a Remote Repository
```bash
git clone https://github.com/<username>/<repository>.git
```

## 5. Fetch and Rebase
```bash
git fetch origin
git rebase origin/master
```

## 6. Merge with a Custom Message
```bash
git checkout master
git merge feature-branch -m "Merge feature-branch into master"
```

## 7. Lightweight Tag
```bash
git tag v1.0
```

## 8. Cherry-pick a Range of Commits
```bash
git cherry-pick <start-commit>^..source-branch
```

## 9. View a Specific Commit
```bash
git show <commit-id>
```

## 10. Commits by Author in a Date Range
```bash
git log --author="JohnDoe" --since="2023-01-01" --until="2023-12-31"
```

## 11. Last Five Commits
```bash
git log -5
```

## 12. Undo a Commit
```bash
git revert abc123
```

```
git stash push -m "wip"
git pull --rebase origin main
git stash pop
# Fix conflict if needed
git push origin main
```
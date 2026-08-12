# git-tutorial

1. Check Git version

git --version

2. Configure Git (First Time)

git config --global user.name "Your Name"
git config --global user.email "your@email.com"

Check configuration:

git config --list

---

3. Create a Repository

Initialize a new repository:

git init

Clone an existing repository:

git clone https://github.com/username/repository.git

---

4. Check Repository Status

git status

---

5. Add Files

Add one file:

git add filename.py

Add all files:

git add .

---

6. Commit Changes

git commit -m "Initial commit"

---

7. View Commit History

git log

Short version:

git log --oneline

---

8. Check Changes

Before staging:

git diff

After staging:

git diff --staged

---

9. Branches

Create branch:

git branch feature

List branches:

git branch

Switch branch:

git switch feature

or

git checkout feature

Create and switch together:

git switch -c feature

---

10. Merge Branches

Go to main:

git switch main

Merge:

git merge feature

---

11. Connect to GitHub

Add remote:

git remote add origin https://github.com/username/repository.git

Check remote:

git remote -v

---

12. Push Code

First push:

git push -u origin main

Next pushes:

git push

---

13. Pull Latest Changes

git pull

---

14. Download Changes Only

git fetch

---

15. Check Current Branch

git branch

---

16. Undo Staging

git restore --staged filename.py

---

17. Discard Local Changes

One file:

git restore filename.py

All files:

git restore .

---

18. Remove File

git rm filename.py

Commit afterwards:

git commit -m "Removed file"

---

19. Rename File

git mv old.py new.py

---

20. Ignore Files

Create a .gitignore file:

__pycache__/
*.pyc
.env
venv/
.idea/
.vscode/

---

21. Show Remote

git remote -v

---

22. Stash Changes

Save work:

git stash –m “”

Restore:

git stash pop

---

23. Delete Branch

Local:

git branch -d feature

Force delete:

git branch -D feature

Remote:

git push origin --delete feature

---

24. Common Workflow

git clone <repo-url>

git switch -c feature

# Write code

git status

git add .

git commit -m "Added login feature"

git push -u origin feature

---

Top 15 Commands Everyone Should Memorize

git init
git clone
git status
git add .
git commit -m "message"
git log --oneline
git branch
git switch branch_name
git switch -c new_branch
git merge branch_name
git remote -v
git push
git pull
git fetch
git restore .


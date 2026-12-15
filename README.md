# Git Lab: Full Procedure (fresh system, start to finish)

Order to remember: **C**ommit, **P**ush, **C**lone, **F**etch, **P**ull, **C**heckout, **R**eset, **D**elete
(Mnemonic: Come Play Catch For Pete's Cat, Really Daring)

Use Terminal on Mac (Git Bash on Windows). GitHub username used below: `Kruti587`

---

## Step 0: One-time setup

```
git --version
git config --global user.name "Kruti"
git config --global user.email "kranbadsh@gmail.com"
git config --global init.defaultBranch main
git config --list
```

Create an EMPTY repo named `git-lab` on GitHub (no README, no .gitignore, no license).
If the terminal asks for a password on push, use a Personal Access Token instead.

---

## Step 1: Commit

```
mkdir ~/git-lab && cd ~/git-lab
git init
git branch -M main
echo "Version control experiment" >> README.md
git add .
git commit -m "initial commit"
```

## Step 2: Push

```
git remote add origin https://github.com/Kruti587/git-lab.git
git push -u origin main
```

## Step 3: Clone (teammate copy makes a change)

```
cd ~
git clone https://github.com/Kruti587/git-lab.git teammate
cd teammate
echo "Contributor: Teammate" >> README.md
git commit -am "Add contributor line"
git push
```

## Step 4: Fetch and Pull

```
cd ~/git-lab
git fetch origin
git log main..origin/main --oneline
git pull origin main
```

## Step 5: Checkout (branch, then merge)

```
git checkout -b feature-login
echo "print('login')" > login.py
git add login.py
git commit -m "Add login.py"
git push -u origin feature-login
git checkout main
git merge feature-login
```

## Step 6: Reset

```
echo "temp change" >> README.md
git commit -am "Temporary change"
git reset --soft HEAD~1
git status
git reset --hard HEAD
git status
```

- Soft reset: undoes the commit but keeps the change staged.
- Hard reset: discards the change completely.

## Step 7: Delete

```
git branch -d feature-login
git push origin --delete feature-login
git rm login.py
git commit -m "Remove login.py"
git push
git log --oneline
```

---

## Screenshots to take

1. Steps 1 and 2: commit and push output
2. Step 3: clone and the teammate's push
3. Step 4: fetch, the log showing the new commit, and the pull
4. Step 5: checkout, push of the branch, and the merge
5. Step 6: soft reset status and hard reset status
6. Step 7: branch delete, remote delete, and git rm
7. Final git log --oneline
8. GitHub repo page showing the commits

## Troubleshooting

- Push asks for a password: use a Personal Access Token.
- "remote origin already exists": git remote set-url origin https://github.com/Kruti587/git-lab.git
- Push rejected: run git pull origin main first, then push again.
- "divergent branches": git config --global pull.rebase false, then pull again.
- "not a git repository": you are in the wrong folder, run cd ~/git-lab

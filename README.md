# Git Commands Practice

Commands: Commit, Push, Clone, Fetch, Pull, Checkout, Reset, Delete

GitHub user: Kruti587. Replace REPO everywhere below with your new repo name.

## Setup (once per system)

```
git config --global user.name "Kruti"
git config --global user.email "kranbadsh@gmail.com"
git config --global init.defaultBranch main
```

Create an EMPTY repo named REPO on GitHub first (no README, no .gitignore, no license).

## 1. Commit

```
mkdir ~/REPO && cd ~/REPO
git init
git branch -M main
echo "Version control experiment" >> README.md
git add .
git commit -m "initial commit"
```

## 2. Push

```
git remote add origin https://github.com/Kruti587/REPO.git
git push -u origin main
```

## 3. Clone

```
cd ~
git clone https://github.com/Kruti587/REPO.git teammate
cd teammate
echo "Contributor: Teammate" >> README.md
git commit -am "Add contributor line"
git push
```

## 4. Fetch and Pull

```
cd ~/REPO
git fetch origin
git log main..origin/main --oneline
git pull origin main
```

## 5. Checkout

```
git checkout -b feature-login
echo "print('login')" > login.py
git add login.py
git commit -m "Add login.py"
git push -u origin feature-login
git checkout main
git merge feature-login
```

## 6. Reset

```
echo "temp change" >> README.md
git commit -am "Temporary change"
git reset --soft HEAD~1
git status
git reset --hard HEAD
git status
```

- Soft reset: undoes the commit, keeps the change staged.
- Hard reset: discards the change completely.

## 7. Delete

```
git branch -d feature-login
git push origin --delete feature-login
git rm login.py
git commit -m "Remove login.py"
git push
git log --oneline
```

## Troubleshooting

- Push asks for a password: use a Personal Access Token.
- "remote origin already exists": git remote set-url origin https://github.com/Kruti587/REPO.git
- Push rejected: run git pull origin main, then push again.
- "not a git repository": you are in the wrong folder, cd into your repo.

# Experiment 7: Git Commands Practice

Commands: Clone, Commit, Push, Fetch, Pull, Checkout, Reset, Delete

Run everything in Terminal (Mac) or Git Bash (Windows). No GitHub login is needed: a local folder `~/exp7/remote/git-lab.git` acts as the remote. Do not paste any line starting with `#` into a Mac terminal. Take one screenshot per step, after its last command.

## Setup (once, no screenshot)

```
git config --global user.name "Kruti"
git config --global user.email "kranbadsh@gmail.com"
git config --global init.defaultBranch main
mkdir -p ~/exp7/remote
git init --bare ~/exp7/remote/git-lab.git
```

## Step 1: Configure and first commit

```
cd ~/exp7
mkdir git-lab && cd git-lab
git init
echo "# Git Lab - Experiment 7" > README.md
printf "print('Hello Git')\n" > app.py
git status
git add README.md app.py
git commit -m "Initial commit: add README and app.py"
git log --oneline
```

## Step 2: Connect the remote and push

```
git remote add origin ~/exp7/remote/git-lab.git
git remote -v
git push -u origin main
```

## Step 3: Clone (octocat repo, then a teammate copy)

```
cd ~/exp7
git clone https://github.com/octocat/Hello-World.git
ls Hello-World
git clone ~/exp7/remote/git-lab.git teammate
cd teammate && git log --oneline
```

## Step 4: Teammate commits and pushes

```
git config user.name "Teammate"
echo "Contributor: Teammate" >> README.md
git commit -am "Add contributor line"
git push
```

## Step 5: Fetch, then pull

```
cd ~/exp7/git-lab
git fetch origin
git status
git log --oneline main..origin/main
git pull origin main
cat README.md
```

`git status` should say the branch is behind by 1 commit.

## Step 6: Branch, checkout and merge

```
git checkout -b feature-login
printf "def login():\n    return 'OK'\n" > login.py
git add login.py
git commit -m "Add login feature"
git branch
git checkout main
ls
git merge feature-login
ls
```

The first `ls` does not show `login.py`; the second one does.

## Step 7: Reset

```
echo "temp line" >> app.py
git commit -am "Wrong commit"
git log --oneline
git reset --soft HEAD~1
git status --short
git reset --hard HEAD
git status --short
git log --oneline
```

- Soft reset: undoes the commit, keeps the change staged.
- Hard reset: discards the change completely.

## Step 8: Delete

```
git push origin feature-login
git branch -d feature-login
git push origin --delete feature-login
git rm login.py
git commit -m "Delete login.py"
git push origin main
git branch -a
```

## Troubleshooting

- "destination path already exists": use `rm -rf ~/exp7` and start again from Setup.
- Step 5 says "up to date": the teammate push in Step 4 did not happen, so redo Step 4.
- "not a git repository": run `cd ~/exp7/git-lab` and try again.
- `pwd` shows which folder you are in.

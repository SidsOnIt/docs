### SET UP LOCAL USER GIT PROFILE
---
```sh
git config --global user.name "<Firstname Lastname>"
git config --global user.email "<user@example.com>"
```
---

### BREAD AND BUTTER
---
STAGE ITEM(S) BY PATH 
```shell
get add <path>
```

LIST STAGE
```sh
git status
```

UNTAGE ITEM(S) BY PATH
```sh
git reset <path>
```

UNSTAGE EVERYTHING
```sh
git reset
```

MOVE ITEM(S) AND RETAIN TRACKING
```sh
git mv <old_path> <new_path>
```

DELETE ITEM(S) AND RETAIN TRACKING
```sh
git rm <path>
```
  
COMMIT TO LOCAL REPO
```sh
git commit -m "<your commit message>"
```

REPLICATE TO REMOTE REPO
```sh
git push
```
---

### REPOS
--- 
NEW REPO
```sh
git init
```

CLONE REPO
```sh
git clone <url or path>
```
---

### BRANCHING
---
CREATE BRANCH
```sh
git switch -c <branchname>
```

SWITCH BRANCH
```sh
git switch <branchname>
```

LIST BRANCHES
```sh
git branch
```

DELETE BRANCH
```sh
git branch -d <branch_name>
```
FORCE DELETE BRANCH
```sh
git branch -D <branch_name>
```  
---

[Official Git CheatSheet](https://git-scm.com/cheat-sheet)

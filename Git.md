### Generating a new SSH Key

1. Create a new SSH Key `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
2. Ensure the ssh-agent is running `eval $(ssh-agent -s)`
3. Add your SSH private key to the ssh-agent `ssh-add ~/.ssh/id_rsa`
4. Add the SSH key to your GitHub account `clip < ~/.ssh/id_rsa.pub`

Currently loaded keys `ssh-add -l`

### Init

`git init`

### Checkout a repository

Copy of local repository `git clone /path/to/repository`

Remote Server `git clone username@host:/path/to/repository`

### Commit

Add `git add <filename>` & `git add .`

Commit `git commit -m "mau mau"`

Status `git status` & `git status -s`

Diff `git diff`

Undo last commit `git revert` (but keep history and adds new history)

### Pushing

`git push origin master` & `git push origin <branch>`

`git remote add origin <github-uri>`

`git push -u --force origin master`

### Branching

Create a new branch `git checkout -b feature_x`

Switch back to master `git checkout master`

Delete `git branch -d feature_x`

Push `git push origin <branch>`

### Update & merge

Update your local repository, `git pull` in your working directory to *fetch* and *merge* remote changes

Merge another branch into your active branch `git merge <branch>`

Preview `git diff <source_branch> <target_branch>`

### Undo deleted branch

To see the hash of branch before deletion `git reflog`

Restore and then create the same branch `git checkout <hash>`

### Log

Short sha in one line `git log --oneline`

Last 3 commits `git log -3`

By author `git log --author="Seppo"`

### Checkout

`git log` -> `git checkout <hash>`

Back to the future `git checkout master`

`git revert --no-commit <hash>..HEAD`

### Random pro tips

#### git revert

This command creates a new commit that undoes the changes from a previous commit. This command adds new history to the project (it doesn't modify existing history).

If a commit has been made somewhere in the project's history, and you later decide that the commit is wrong and should not have been done, then `git revert` is the tool for the job. It will undo the changes introduced by the bad commit, recording the "undo" in the history.

#### git checkout

This command checks-out content from the repository and puts it in your work tree. It can also have other effects, depending on how the command was invoked. For instance, it can also change which branch you are currently working on. This command doesn't make any changes to the history.

If you have modified a file in your working tree, but haven't committed the change, then you can use `git checkout` to checkout a fresh-from-repository copy of the file.

#### git reset

This command is a little more complicated. It actually does a couple of different things depending on how it is invoked. It modifies the index (the so-called "staging area"). Or it changes which commit a branch head is currently pointing at. This command may alter existing history (by changing the commit that a branch references).

If you have made a commit, but haven't shared it with anyone else and you decide you don't want it, then you can use `git reset` to rewrite the history so that it looks as though you never made that commit.
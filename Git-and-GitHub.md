# GIT
***

GIT is a version control system that was started by Linus torvalds.

* git directory - git stores metadata and object database for your project
* working directory - checkout of one version of your project
* staging area - this is a file contained in git directory, which has information about what goes in your next commit.

version control is a system that records changes to your files or set of files over time so that you can recall specific version later.

### version control provides : 
* add files to version control
* track changes
* revert files to previous state(rollback)
* label and tag
* compare changes and search through history
* track files permissions, etc.,

### basic git workflow : 
1. modify the files in your working directory
1. you stage the files, adding snapshot of them to staging area
1. you do a commit, which takes the files as they are in the staging area and stores that snapshot permanently to git repository.

# GITHUB : 
* Web based hosting service for version control using git. 
* This offers both private and free repositories on the same account.
* GITHUB Wiki are the place to share long-form content about your project(how to use, design, manifestos, supported features,etc).

## GITHUB Terminalogy :
### Repository : 
It is a storage space where you store your projects.This can be a directory or space on github. Local repo is on your machine and remote repo can point to elsewhere.

### Clone : 
* Copies an existing git repository from a remote source.
* fetches all source code files and history to local machine.
* creates a remotes connection called origin that point back to original repository.

### Add and commit
* `git add` to add changes in your working directory to staging area. Git will be include these changes during next commit.
* `git commit` to commit saved changes to history
* `git commit -am "<comment>"` to add and commit in one command.

### Push

* Git push transfers commits from your local repository to remote repository.
* if your repo diverged from remote repo's history, git will prevent the push ( --force option to overwrite history/commands in remote repo but be careful)

### branch

* Branch is an isolated copy of your working environment and history
* Commits are recorded in the history for the current branch
* create and delete branches when needed.
* master is also a branch.
 
### fetch

* use git fetch to grab commits from remote repository
* these are stored as branches
* you can review and use git merge to merge in to your repository

### merge
* way of taking one branch and merging its history/commits to another branch
* if git unable to merge two files it will stop, you need to manually resolve a merge conflict

### pull request
* git fetch and merge in one command
* a way to notify others that a branch is ready to review
* pull request provides collaborators with the ability to discuss and make comments about changed code.
* usually the branch is then merged with another branch (master/central and is discarded.

### Head

Head is a simply a reference to the top of the branch nothing but currently checked out commit.

### UpStream

The original remote repository from which you cloned is often referred as upstream.


Install GitHub Desktop application for windows to play around with github repositories in your local desktop. This link has list of git gui application for different platform, <br>
https://git-scm.com/download/gui/windows

## configure github

Run below commands for the first time before you start running github commands,

```
$ git config --global user.name "balakrishnan"
$ git config --global user.email "mbala.tech@gmail.com"
```

## clone your first project

* create a folder to clone git project
```
$ mkdir mathcalc
```
* from the new folder run,
```
$ git clone https://github.com/balakrishnanm/python-dev.git
```

## commit changes

### modifying an existing file
after making changes with your code, do git status and that tells you list of changes which you have made,
```
$ git status
```

commit code changes from staging area to local repository with proper commit statement
```
$ git commit -am "changes done for feature1"
```
if you use option -a, this will automatically stage files that are modified/deleted but for new files you need to run 'git add -A`. If you do not use -a, you need to mention explicitly the list of files which you want to stage.

now push your code to respective branch in remote repository,
```
$ git push origin master
```
here, the changes got pushed to master branch.

have this option enabled,
```
$ git config --global push.default simple
```
so that now you can do push with only,
```
$ git push
```

### add new file
* create a file file.txt in your local repository. Run below command to add new files,
```
$ git add -A
```
now git will start tracking of the new files.

* git commit 
```
$ git commit -am "added file.txt"
```
* push local commit to remote repo
```
$ git push
```

### remove a file
* to remove file.txt from git repository, run below command
```
$ git rm file.txt
```
now git will start tracking of the new files.

* git commit 
```
$ git commit -am "removed file.txt"
```
* push local commit to remote repo
```
$ git push
```

## git pull

git pull incorporate changes from a remote repo to your local branch. it is a shorthand for `git fetch` followed by `git merge`

```
$ git pull
```

## work on branch

the branch can be created from github.com by clicking on the "branch:master" button followed by typing your new branch name(example branch : dev).

before check out a branch in to local system, you need to run git fetch to download branch,
```
$ git fetch
```

then checkout a branch
```
$ git checkout dev
```

now the changes that you commit to this repository will go branch `dev`.

use `git log` to know which branch your local repository is pointing to.

## merge branch to master

here the scenario is that the repository contains a branch `dev`. After making code changes with dev, this needs to merged with master branch so that master branch is up to date with all your changes.

* first checkout branch dev
* make changes on source
* commit changes to dev branch
* create "pull request" in github.com under "Pull Requests" tab from dev to master.
* once request created, the request can be seen under "Pull requests"
* click on the request and it will display "merge pull request"
* click on "merge pull request", it will show if any conflicts, you need to resolve that.
* after resolving conflicts, click on "confirm merge" to merge dev with master branch.
Ideally you can have new branch for any enhancement for your project, once done, merge code from branch to master and then delete the branch.

## multiple users working on a single branch

suppose if more than one collaborators working on a branch, then they have to be careful before they make any changes to the branch because before any commit to the remote repo if there are any conflict it has to be resolved and pushed.

* collaboratorA checked out branch dev
* collaboratorA making changes on source
* meanwhile collaboratorB checked out branch dev and made commit
* so collaboratorA before making his change pushed to remote repo, he need to check for any conflicts
* normally this will come if both collaborators working on same file
* so collaboratorA after performing local commit, he has to run `git pull`
* git pull will fail if any conflicts between collobaratorA and collobaratorB  changes, so first resolve conflicts using mergetool
**Linux :**
```
$ git config merge.tool vimdiff
$ git config merge.conflictstyle diff3
$ git config mergetool.prompt false
```
https://stackoverflow.com/questions/161813/how-to-resolve-merge-conflicts-in-git
resolve the conflicts.
* do git commit after review
* now do git push with consolidated changes.

## release

Link : <br>
https://medium.freecodecamp.org/how-to-use-github-as-a-pypi-server-1c3b0d07db2
https://stackoverflow.com/questions/53122766/best-workflow-and-practices-for-releasing-a-new-python-package-version-on-github
https://pip.pypa.io/en/stable/reference/pip_install/#git

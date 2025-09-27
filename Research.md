# Git

## What is Git?
Git is a one of the way for version control system. It manages all of the changes at repositories and index them. You can think that like a change log. When every commit, it creates new index numbers and it lives at repository for ever if you don't rebase it. Also it helps to contributing for multi-person projects.

## Git Commands
Some of the most commonly used git commands are:

`git init`
This command initialize git repository at current folder.

`git clone`
This command clone git repository from another git repository. It does not only network connection, another git repository at disk can be remote also

`git add`
This command add update index with pointed folder or file for next commit. It can be used as git add foo (points file) or git add . (points all of the folder)

`git commit`
This command creates new index with last changes. The index numbers and changes in commit are immutable. Commit messages are highly recommended for better git usage

`git branch`
This command creates new branch for current repository. Branches are used for isolated development area.

`git checkout`
This command is using for nacigating between branches and also it moves 'HEAD' of repository

`git merge`
This command merges branches. It depends on which branch the last checkout was at.

`git pull`
This command pull the all of the data from remote with repository and merges with current branch at local disk.

`git push`
This command push HEAD to the remote repository.

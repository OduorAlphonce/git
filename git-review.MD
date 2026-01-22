# GIT PROJECT
This project is all about building git skills through short tasks that are to completed.Git is a powerful and widely used tool for tracking changes in your projects, collaborating with others, and ensuring the integrity of your code.

## SETTING UP GIT

sudo apt install git -all

# configuration

git config --global user.name "aloduor" 

git config --global user.email "alphonceoyunga@outlook.com

mkdir work

cd work

mkdir hello

## Git Initialize

cd hello

touch hello.sh

Inserted the "echo "Hello, World""

git init 

## Git commits to commit 
staging changes using the git tool is quite as it comes with certain commands.
 

# checking status of your repository

git status

change the content in hello.sh file

# adding unstage files

git add hello.sh

# commiting changes 

git commit -m "Added hello.sh"

# Unstaging files

git restore --staged hello.sh

# Interactive Patching

change the content in the hello.sh file

git add -p hello.sh

y - stage this hunk

n - do not stage this hunk

q - quit; do not stage this hunk or any of the remaining ones

a - stage this hunk and all later hunks in the file

d - do not stage this hunk or any of the later hunks in the file

g - select a hunk to go to

/ - search for a hunk matching the given regex

j - leave this hunk undecided, see next undecided hunk

J - leave this hunk undecided, see next hunk

k - leave this hunk undecided, see previous undecided hunk

K - leave this hunk undecided, see previous hunk

e - manually edit the current hunk

? - print hel

# Unstaging a patch

Oops! you made a mistake and need to unstage the patch you just staged , don't worry git has a command that does just that.

git reset or restore -p filename

## History

# showing full history of work

 git log

# Oneline History

This option is a shorthand for --pretty=oneline --abbrev-commit used together. It takes each commits and prints it on a single , which is useful for if you're looking for a lot of commits

git log --oneline

# controlled history

This shows the last n commits.

 git log -n 2

 The --since flag shows the limit to those made in the specified date .

 git log --since "5 mins ago"

# personalized format

git log --graph --pretty=format:'%h %ad | %s%d [%an]' --date=short

## Check it out

# Restore First Snapshot

reset to first commmit.

git checkout HEAD~0

# Restore Second Recent snapshot

git checkout HEAD~1

# Return to Latest Version

git checkout master

## TAG me 

# Referencing Current Version

git tag v1

# Tagging Previous Version

git tag v1-beta HEAD~1

# Listing Tags

git tag

# Navigating tags


git checkout v1

git chekout v1-beta

git checkout main

## Changed your mind?

# Reverting Changes

add the bad comment into the hello.sh file

git checkout -- hello.sh

# Staging and cleaning

introduce unwanted changes to the hello.sh file

git add hello.sh - stage the chnages

git reset HEAD hello.sh or (git restore --staged hello.sh)

followed by git checkout -- hello.sh

# Revert committed change

add changes to the hello.sh file

git add hello.sh -stage changes 

git commit -m "" - commit stages 

git revert HEAD --no-edit

cat hello.sh - confirm the file

# Tagging and Removing commits

# tag current state before deleting

git tag oops

# delete commits made after v1 and ensure head points to v1.

git reset --hard v1

# Displaying Logs with deleted commits 

# showing deleted logs,focusing particularly on the commit tagged oops.

git reflog

# Cleaning Unreferenced Commits

# Ensure that unreferenced commits are deleted, no logs for the commits should be seen.

git tag -d oops

# Expire all reflogs after deleting oops tag

git reflog expire --expire=now --all

# Garbage collection.

git gc --prune=now --aggressive

# Author Information

add author comment to hello.sh

git add hello.sh

git commit -m "Added author information"

add author email to comment 

git commit --amend --no-edit

## Move it

# Moving hello.sh.

mkdir lib 

git mv hello.sh lib/

git commit -m "moved hello.sh ito lib directory" 

# creating a makefile

touch Makefile

git add makefile - stage changes 

git commit -m "added make file" - commit changes


## blobs, trees and commits

Git Internals

cd .git/

blobs - the  binary large objects refer to the cotents in a file at a particular point of time.

trees - represents the directory(folder) at a particular point of time.

objects/ → stores blobs, trees, commits. This is the core storage area of all the data that makes up a repository

commits - snapshots and metadata. This is essentially a record of changes.

refs/ → branch & tag pointers.  these are lightweight names that tell Git which commit a branch, tag, or remote is pointing to.

HEAD → current branch pointer. This a symbolic refernce to the current branch's latest commit

config → repo configuration. this is how Git stores configuration settings for your repository, user, or system. It controls Git’s behavior, identity, and preferences

Inspect Objects.

# getting latest object hash 

git rev-pasre HEAD

# show  the object type 

git cat-file -t HEAD

# pretty-print the content

git cat-file -p HEAD

# Dumping Directory tree

git ls-tree HEAD

git ls-tree HEAD:lib

git cat-file -p HEAD:lib/hello.sh

## Branching

# creating and switching into a new branch

git checkout -b greet or git switch -c greet

# create a greet.sh file in lib directory

cd lib

touch greet.sh

git add lib/greet.sh - stage changes made on the file

git commmit -m "Add greet function" - commit chnages 

# update hello.sh file , stage and commit

git add hello.sh - stage changes 

git commit -am "added greet function" - commit changes 

# update Makefile & commit

git commit -am "Update Makefilfor greetbranch"

# compare branches

git switch master

# differences between makefile , hello.sh & greeter.sh

git diff master greet -- Makefile lib/hello.sh lib/greeter.sh 

# README & Commit Tree

echo "This is the Hello World example from the git project." > README.md

git add README.md

git commit -m "Add README.md to master"

Example of tree

*---*---* master
     \
      *---*---* greet

git log --oneline --all --graph

## Conflicts, merging and rebasing

git checkout greet - get into greet 

git merge master - merge when in greet branch

git checkout master -  to get to master

edit hello.sh

git add lib/hello.sh - stage changes made to hello.sh

git commit -m "Interactive hello" - commit changes 

git switch greet - get into greet

git merge master - try to merge master but a conflict occurs

# Resolving conflicts 

manually acceppted incoming changes on the vs code text editor

# staged changes

git add lib/hello.sh

# rebase greet

git reset --hard HEAD~1

git rebase main - but did not excute due to another conflict i had

git rebase --continue to rebase and update refs/heads

# merge

git switch master

git merge greet

# Explanation

Fast-forward: branch pointer moves forward

Merge: creates a merge commit

Rebase: rewrites history, linearizes commits.


## Local and remote repositories

git clone hello cloned_hello

# cd cloned_hello the run the command bellow.

git log

# Displaying name of the remote reporitory and providing more info.

git remote -v

# Listing all remote and local branches.

git branch -a

# updating and committing changes on the original repository.

git commit -am "Added clause for change"

# Fetching 

cd cloned_hello
 
git fetch

git log --oneline --all
 
git merge origin master

# single equivilant

git pull

# Adding a local branch to track the remote branch.

git checkout -b greet origin/greet 

# Adding a remote to the Git repository and pushing branches to the remote.

cd cd cloned_hello

git remote add local /home/aloduor/work/hello


git push -u origin master

git push -u origin greet

## Bare repositories

A Bare repository  in Git is a repository that contains all the projects and metadata for example the .git folder but no actual project folders and files to edit.

(i) Creating a bare repository 

git clone --bare hello hello.git 

(ii) Add remote & push

cd hello

git remote add shared ../hello.git

# to confirm run 

git remote  -v

# editing readme file

git add README.md

git commit -m "new changes"

git push shared master greet

cd ../

# cd clone_hello 

git remote add shared ../hello.git

git checkout master

git pull shared master

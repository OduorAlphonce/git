# GIT PROJECT
This project is all about building git skills through short tasks that are to completed.Git is a powerful and widely used tool for tracking changes in your projects, collaborating with others, and ensuring the integrity of your code.

## SETTING UP GIT
installing :
<sudo apt install git -all>

command :
<git config user.name>

<git config user.email>

## Git Initialize
The initialize command sets your repository into a Git repository, thus allowing changes to be tracked, creating branches and saving versions of the project.

command:
<git init> 

##### Git commits to commit 
staging changes using the git tool is quite as it comes with certain commands

# checking status of your repository

<git status>

# adding unstage files

<git add filename>

# commiting changes 

<git commit -m>

# Unstaging files
Incase you are at a mistake after staging a file you could all use Gits way of unstaging files 

<git restore --staged filname>

# Interactive Patching
This is a small CLI application which intelligently divides unstaged changes into hunks.

<git add -p>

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

<git reset or restore -p filename>

## History

# showing full history of working 

 <git log>

 # Oneline History
 This option is a shorthand for --pretty=oneline --abbrev-commit used together. It takes each commits and prints it on a single , which is useful for if you're looking for a lot of commits
Show only the last n commits.
 <git log --oneline>

 # controlled history
This shows the last n commits

 <git log -n>

 The --since flag shows the limit to those made in the specified date 

 <git log --since>

# personalized format
This uses a format specifies to show what modifications by the author or committer with the SHA of the commit.

<git log --graph --pretty=format:'%h %ad | %s%d [%an]' --date=short>

## Check it out

# Restore First Snapshot

reset to first commmit
<git checkout HEAD~0>

# Restore Second Recent snapshot

revert to the second most recent snapshot
<git checkout HEAD~1>

# Return to Latest Version

revert to the latest version of the hello.sh file
<git checkout master>

## TAG me 

# Referencing Current Version
tagging the current version of the repository as v1

<git tag v1>

# Tagging Previous Version

tagging the previous version prior to the current version without using commit hashes to navigate through history.

<git tag v1-beta HEAD~1>

# Listing Tags
Displaying a list of the present tags in the respository

<git tag>

# Navigating tags
to navigate through different versions use ;

<git checkout v1>
<git chekout v1-beta>
<git checkout main>

# Changed your mind?

# Reverting Changes
(i) undo Unstaged changes: 
<git checkout -- hello.sh>

(ii) undo staged changes: 
<git reset HEAD hello.sh> followed by <git checkout -- hello.sh>

(iii) Revert committed change:
<git revert HEAD --no-edit>

# Tagging and Removing commits
(i) tag current state before deleting:
<git tag oops>
(ii) delete commits made after v1 and ensure head points to v1
<git reset --hard v1>

# Displaying Logs with deleted commits 
(i)showing deleted logs,focusing particularly on the commit tagged oops:
<git reflog>

# Cleaning Unreferenced Commits
(i)Ensure that unreferenced commits are deleted, no logs for the commits should be seen :
<git tag -d oops>
(ii)Expire all reflogs after deleting oops tag:
<git reflog expire --expire=now --all>
(iii)Garbage collect:
<git gc --prune=now --aggressive>

# Author Information
<git add hello.sh>
<git commit --amend>

## Move it
(i)Moving hello.sh:
mkdir lib 
<git mv hello.sh lib/>
<git commit -m "moved hello.sh ito lib directory">
(ii)creating a makefile
<touch Makefile>
<git add makefile>
<git commit -m "added make file">

## blobs, trees and commits
Git Internals
cd .git/
.git Directory

objects/ → stores blobs, trees, commits

commits - snapshots and metadata

blobs - file contents

tree - directory listing

refs/ → branch & tag pointers

HEAD → current branch pointer

config → repo configuration

Inspect Objects
git cat-file -t HEAD
git cat-file -p HEAD
git ls-tree HEAD
git ls-tree HEAD:lib
git cat-file -p HEAD:lib/hello.sh

## Branching

# creating and switching into a new branch
(i) Creating a local branch: 
<git checkout -b greet> or <git switch -c greet>

(ii) create a greet.sh file in lib directory:
cd lib 
touch greet.sh
<git add lib/greet.sh>
<git commmit -m "Add greet function>

(iii) update hello.sh file , stage and commit:
<git add hello.sh>

<git commit -am "added greet function>

(iv)update Makefile, commit : 
<git commit -am "Update Makefilfor greetbranch">

(v) compare branches:
to switch between branches

<git switch >

<git diff master greet -- Makefile lib/hello.sh lib/greeter.sh >

# README & Commit Tree
<echo "This is the Hello World example from the git project." > README.md>

<git add README.md>

<git commit -m "Add README.md to master">

(ii) Example of tree :
*---*---* master
     \
      *---*---* greet

<git log --oneline --all --graph>

## Conflicts, merging and rebasing
(i)Merge master into Greet :
<git checkout greet> get into greet 

<git merge master> merge when in greet branch

(ii) Conflicts :
<git checkout master> to get to master
# edit hello.sh
<git add lib/hello.sh>

<git commit -m "Interactive hello">

merging master to greet :
<git switch greet>

<git merge master> conflict occurs since the hello.sh in master is ahead as compared to th one in greet branch.

(iii) Resolving conflicts :

manually acceppted incoming changes .

staged changes ;
<git add lib/hello.sh>

<git rebase --continue> to rebase and update refs/heads

merging greet into branch master :

<git merge greet>

Explanation

Fast-forward: branch pointer moves forward

Merge: creates a merge commit

Rebase: rewrites history, linearizes commits.


## Local and remote repositories

(i)cloning :
<git clone hello cloned_hello>

(ii) logs : 
cd cloned_hello the run the command bellow

<git log>

(iii) Displaying name of the remote reporitory and providing more info :

<git remote -v>

(iv) Listing all remote and local branches :

<git branch -a>

(v) updating and committing changes on the original repository :

<git commit -am "Added clause for change">

(vi) Fetching :

cd cloned_hello
 
<git fetch>

<git log --oneline --all>
 
<git merge origin master>

single equivilant :
<git pull>

(vii) Adding a local branch to track the remote branch :

<git checkout -b greet origin/greet >

(viii) Adding a remote to the Git repository and pushing branches to the remote :

cd cd cloned_hello

<git remote add local /home/aloduor/work/hello
>

<git push -u origin master>

<git push -u origin greet>

## Bare repositories

A Bare repository  in Git isa repository that contains all the projects and metadata for example the .git folder but no actual project folders and files to edit.

(i) Creating a bare repository :

<git clone --bare hello hello.git >

(ii) Add remote & push:

cd hello

<git remote add shared ../hello.git>

to confirm run :

<git remote  -v>

making changes on the README.md file :

<git add README.md>

<git commit -m "new changes">

<git push shared master greet>

cd ../

cd clone_hello :

<git remote add shared ../hello.git>

<git checkout master>

<git pull shared master>

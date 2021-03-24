# Using Git
### Requirements
Before you continue make sure you have set up the git repository and are enthusiastic about learning.

## Terminology
* Commit - Is a snapshot of the repository.
* Stage - Adds a file to the next commit.
* Branch - A divergence from the main line of code. 
* Repository (repo) - A collection of branches.
* master - For the majority the master branch is the official branch and no one EVER changes this branch.
* Clone - Download a copy of that repository.
* Push - Send branch info from local machine to a remote server.(Basically updating the branch on GitHub.com)
* Pull - Replace local branch with version of branch on server.
* Rebase - Resets the local repository to match the the remote branch.
* Pull Request - A feature on GitHub that allows the merging of two branches.

## How to Use Git
When you complete a goal/task, it is recommended you make a save point. This is called committing your code.

### Committing your code

In VSCode on the left side select the Git icon from the side bar.

![vsc-git](https://i.postimg.cc/0jzs6JZx/VSCode-Git.png)

The menu will show a list of changes to every file.

![git-changes](https://i.postimg.cc/YCSFmR2w/vsc-gitmenu-Changes.png)

You can pick specific files to include in the next commit by clicking the plus (+) icon next to each file, or you can add all changed files by clicking the plus (+) icon at the top.

When all desired files are under the "Staged Changes" section you can write a short description of what changed in the message box at the top. When you are ready click the checkmark above the message box to commit.

![git-staged](https://i.postimg.cc/SxKZNcwn/git-Staged.png)

Now you have successfully committed your code but if you want to share it you need to push the local repo.

### Pushing the local repo

**Try to push your local repo at least once a day, pull from the remote repo before you start writing code.**

To push your local repo start by clicking on the three horizontal dots towards the top of the git menu.

![git-push](https://i.postimg.cc/brtZRVDZ/gitPush.png)

From that menu select push.

If all goes well it should push your local repo to origin, which is the name of the remote repo.

### Pushing errors

Check list for words/phrases in your error message, and go to the assigned number.

1. No tracker/tracking.
1. Refused to merge.
1. Upstream... does not exist... want to publish branch?

#### 1 
This is a relatively easy fix.
Open a terminal window inside VSCode.
(Terminal -> New Terminal)

It should open at the bottom of the window. Run the following command while filling in your branch name where specified:

`git branch --set-upstream-to=origin/<branch name>`

For example if the branch name is "mike" you would run: git branch --set-upstream-to=origin/mike


#### 2
This means that the local repo is not synced with the remote repo.
To fix this click the 3 horizontal dots towards the top and select pull. 
If error occurs please refer to list above.


#### 3
Super simple fix. Click yes to create an upstream branch.
If you get an error try doing the steps in scenario 1
## Branch -- `git branch`   

### Creation

In Git 1.7.0 and later, you can checkout (create) a new branch:

`git checkout -b <branch>` or `git branch <branch>`

### Push the created branch to remote

Then push with the -u (short for --set-upstream) option:

`git push -u origin <branch>`

### Rename a branch 

If you want to rename a branch while pointed to any branch, do:

`git branch -m <oldname> <newname>`

If you want to rename the current branch, you can do:

`git branch -m <newname>`

If you want to push the local branch and reset the upstream branch:

`git push origin -u <newname>`

And finally if you want to Delete the remote branch:

`git push origin --delete <oldname>`

A way to remember this is -m is for "move" (or mv), which is how you rename files. Adding an alias could also help. To do so, run the following:

`git config --global alias.rename 'branch -m'`

If you are on Windows or another case-insensitive filesystem, and there are only capitalization changes in the name, you need to use -M, otherwise, git will throw branch already exists error:

`git branch -M <newname>`

## Update git branches from master

You have two options:

The first is a merge, but this creates an extra commit for the merge.

Checkout each branch:

`git checkout b1`

Then merge:

`git merge origin/master`

Then push:

`git push origin b1`

Alternatively, you can do a rebase:

`git fetch`
`git rebase origin/master`

## Switch/change branch

Switch branch using git switch
A quick way of switching branch on Git is to use the “git switch” command and specify the name of the branch you want to switch to.

If the destination branch does not exist, you have to specify the “-c” option (for “create branch“), otherwise you will get an error message when switching to that branch.

`git switch <existing_branch>`

`git switch -c <non_existing_branch>`

Or another alternative:

Now that you made sure that your branch exists, you can switch from the master branch to the “feature” branch by executing the “git checkout” command.

`git checkout feature`

## Push all branches in one time

The simplest way is to do:

`git push --all origin`

This will push tags and branches.
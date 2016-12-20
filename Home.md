## Step 1 - Install git
1. Download git from https://git-scm.com/
1. Install git on computer using default settings

## Step 2 - Personalize your git
These configurations are important to let other people know who you are when pushing commits

1. `git config --global user.name "First Last"`
1. `git config --global user.email my_email@example.com`

## Step 3 - Clone our repository to your computer
1. Go to our repository and click the "clone or download" green button
1. Copy the URL
1. Right-click desired location on your computer
1. Click on "Git Bash Here"
1. Type and enter: `git clone URL_HERE`
1. Type and enter: `cd DIRECTORY_NAME` This will move you into the directory of our project, alternatively, you can just right-click inside the directory of our project and "Git Bash Here". You should be in the master branch of the repository by now indicated by the "master" keyword in parentheses.

## Step 4 - Make a branch
Every time you want to work on something, create a branch for it. This will help isolate work and prevent conflicts with other people when merging back to the master branch. Keep the branch name specific and not too general. We want to avoid conflicts.

1. Type and enter: `git branch branch_name` Please keep branch name lowercase with underscores
1. Type and enter: `git checkout branch_name` This will move you into the branch you made. `git checkout master` will move you back onto the main branch

From this point, make changes to the project while you are inside this branch. Remember not to edit anything else besides what the branch specifies. If you need to edit something unrelated to your branch, please create another branch and edit that one. If it is an extremely small edit and stable then it would be fine to push directly to master. Anything developmental should be on branches.

!!! Please make a seperate scene in unity when working on your branch, this will prevent merge conflicts.

## Step 5 - Add, commit, and push to branch
Now that you have finished making your changes to the project, its time to upload your changes to the branch where everyone could see online.

1. Type and enter: `git add .` This will add all changes within the directory. Alternatively, `git add -A`
1. Type and enter: `git status` This will show you the items you are preparing to commit
1. Type and enter: `git commit -m "MESSAGE_RELEVANT_TO_CHANGES"` When writing a message, specify what you added, changed, or deleted. You can also omit the quotation marks to go into VIM but keep the message all in one line. This commit command saves the changes locally into your computer
1. Type and enter: `git push origin branch_name` This command saves the changes to the online repository where everyone can view. If you are wondering the meaning of origin, it is the remote repository url. This means you are pushing to the branch of the remote repository. Use `git remote -v` to see which remote repository you are using. _**Alternatively**_, use `git push --set-upstream origin branch_name` to push and track the remote branch. This way you can just type `git push` the next time you want to push something on your branch
1. Type and enter: `git status` once more to check if everything is ok

After your first push from your branch, everyone is able to see your branch and your commits from the repository online. Other members can also help contribute to that branch.

## Step 6 - Update your branch
Now that you have published your branch to the remote repository, your team members may push to the branch. Normally we have one person working on one branch at a time but another member may choose to contribute to the branch. Now if a person pushes to the branch that means you are working on an older version of the branch. You must update your branch to the latest one.

1. Change branch location to branch_name: `git checkout branch_name`
1. Check if you are behind in commits: `git status`
1. Fetch and merge the latest changes from branch_name: `git pull origin branch_name`

**_(Optional)_** Once you updated your branch within itself, update your branch relative to master. You can do these optional steps to test your branch with the latest stable version

1. Fetch and merge the latest changes from master to your branch: `git pull origin master`
1. Fix any conflicts
1. Push the updated branch: `git push origin branch_name`

A way to get a notification if someone pushed to your branch is through email. This email notification can only be activated by the **owner** of the repository. Otherwise, you would have to check using `git status` consistently.

## Step 7 - Merge branch with master branch
At this point the branch you are working on is stable (meaning no bugs), procede to merge it with the master branch

1. Change branch location to master: `git checkout master`
1. Fetch and merge the latest changes from master: `git pull origin master`
1. Fetch and merge your stable branch with the master branch: `git pull origin branch_name`
1. Fix any conflicts (if you did step 6 optional it should be resolved already)
1. Push the finalized master branch: `git push origin master`
1. Once master branch is stable, delete the developmental branch locally : `git branch -d branch_name`
1. Then delete the developmental branch remotely: `git push origin --delete branch_name`

## Other helpful stuff
* If you accidentally added something you didn't want to add, use `git reset`
* If you accidentally committed something "locally" you didn't want to commit, use `git reset --soft HEAD~1` to remove the local commit but keep the information. Use `git reset --hard HEAD~1` to remove the local commit and delete the information
* If you accidentally pushed something you didn't want to push, you have to do another push with the correct changes
* To reduce clutter and merge conflicts, apply the gitignore file to your branch. If you do not have the gitignore file then get it from the master branch: `git checkout master -- .gitignore` then apply it: `git rm -r --cached .` `git add .` `git commit -m "gitignore applied"`
* Bash will remember changes even if you exit the application so local changes are saved
* `git log` will show you the commit history
* Refer to https://confluence.atlassian.com/bitbucketserver/basic-git-commands-776639767.html for simple information about git
* Refer to https://git-scm.com/docs for detailed information about git
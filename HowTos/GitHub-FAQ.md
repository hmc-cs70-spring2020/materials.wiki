*The questions and answers on this page were modified from old Piazza posts from students and instructors involved with CS70 in the past.*

### Q: Why can’t I push my commits? I have been following the steps on the wiki for using git without issue but I got the following error message after running `git push`. 
```
git push
Permission to ….. denied 
 ```

**A:** You are probably pushing to a read-only repository. This can happen if you forgot to checkout the develop branch and are instead working on the master branch, or if you forgot to clone the origin. See below for more information on how to move your changes from the master branch to the develop branch. 

 
### Q: Help! Our team accidentally committed several times to the master branch (instead of working on the develop branch). How can we move our commits on the master branch to the develop branch and put the repository back like we were supposed to? 
 
**A:** There are three options you can try.
1. Type `git checkout develop` to move to the develop branch and then type `git merge master` to copy all the changes from the master branch onto the develop branch. Then do a hard reset on the master branch with the command `git reset --hard origin/master`. 
 
2. Copy your working directory to a new location to backup your changed files (you can use the command `cp -R <olddirectoryname> <newdirectoryname>`). Switch to the develop branch with the command `git checkout develop`. Paste your changed files into the develop branch and commit the changes. It's ugly but it works!
 
3. Type `git branch develop2` to create a new branch named develop2 with all of your commits from master. Then, do a hard reset of master with `git reset --hard origin/master` - your commits still exist in the new develop2 branch. Then, run `git checkout develop2` to switch to the new develop2 branch with all of your commits from master. Lastly, move the develop2 branch to the develop branch with the command `git branch -M develop2 develop` (essentially, this command overwrites the contents of develop with the contents of develop2). See more on this solution at [https://github.com/blog/2019-how-to-undo-almost-anything-with-git](https://github.com/blog/2019-how-to-undo-almost-anything-with-git).   
 
 
### Q: When I push to GitHub, there appears to be a ._.DS_Store in every folder and ._Makefile in asciimation. These files are not shown in my directory on Knuth. Should I tell git to ignore these files when pushing? 

**A:** Yes! You should use the .gitignore file tell git to ignore these pesky files when pushing. Add the names of the files you want to ignore to .gitignore. Don’t forget to remove the existing pesky files using `git rm`. 

*Note:* ._.DS_Store and ._Makefile do not appear on Knuth because their names start with a period, which makes them hidden. To view the hidden files in your directory, type `ls -A`. 


### Q: Immediately after cloning the Homework 0 repo, I tried typing `git status` into the command line and got this:
```
fatal: Not a git repository (or any of the parent directories): .git
``` 
### Why can’t I access the cloned repository?
 
**A:** Make sure to cd into the corresponding directory. `git clone` does not automatically go into the folder of your cloned repo.


### Q: How do we move our files over to Knuth to test them there and run linecheck? We tried using the command `scp ` but it didn't do anything. 

**A:** You can checkout a copy of your git repo on Knuth the same way you would on another computer. The copy you checkout on Knuth will have all the changes that you have pushed to the repo so far. 

Additionally, anything you work on on the lab Macs should be mirrored on Knuth (i.e., if your repository is in your home directory on one of the lab Macs, it should already be in your home directory on Knuth. 

Lastly, check your scp syntax. Did you type `scp /local/path/to/file username@knuth.cs.hmc.edu:/remote/path/to/file`?


### Q: I ran `git status` before submitting my assignment but I still got a point deducted. Why is that?

**A:** The point of running `git status` before turning in your work is to check that you have all the necessary files (and only the necessary files) committed and pushed. Points are deducted if you have committed and pushed extra unnecessary files or have failed to commit and push some changes to your required files. 

Note that the output of git status has 4 main parts: the branch you are on; the number of differences (commits) between your branch and the origin; changes not staged for commit; and changes staged for commit. 

Use the output of `git status` to check that you don’t have any changes to commit and check your repository on the GitHub web interface for extraneous files that may have been pushed. See “GitHub’s Use Cycle” on [https://github.com/hmc-cs70-spring2017/Materials/wiki/GitHub-Tips](https://github.com/hmc-cs70-spring2017/Materials/wiki/GitHub-Tips) for more information about `git status`. 

 
### Q: My partner and I accidentally pushed our files into an old homework repository. How can we undo this? 

**A:** Use the command `git revert` to put the old repository back to where it was before you pushed the changes. Then be sure to push the files to the correct repository! 
See [https://github.com/blog/2019-how-to-undo-almost-anything-with-git](https://github.com/blog/2019-how-to-undo-almost-anything-with-git) for more details. 
 
 
### Q: My partner and I submitted our pull request, but have realized that we left some extra files in our repository. How can we remove something that has been committed and pushed?

**A:** You have a couple of choices. 
 
From the web interface, you can navigate to the file you want to get rid of, then use the trash can icon to delete it. 

From the command line, you can delete the file just like you would if you weren't in git, BUT put "git" in front of the command: 
```
git rm mybadfile.thatidonotwant
```
Then you'll need to `git commit` and `git push` to save and sync the change to GitHub. 


### Q: I am trying to submit a pull request for HW0 but it is saying that there isn't anything to compare between master and develop. I have been committing and pushing to git throughout the assignment so I don't know the problem here. Please help!

**A:** For Homework 0, there is no `develop` branch. You can skip this step for Homework 0, but should do it for all subsequent assignments.


### Q: We understand that we are supposed to build off of our Homework 3 code in Homework 4. So, does that mean we should move the files we are editing that were originally a part of Homework 3 into Homework 4 or that we should rewrite the code for Homework 4?

**A:** You can copy your files from Homework 3 to Homework 4 (and `git add` them).


### Q: When I try to push to my homework repository, the push fails and I get the following error message. What can I do to resolve this?  
``` 
To https://github.com/hmc-cs70-spring2017/Homework-03_cricket_orca.git
 ! [rejected]        develop -> develop (fetch first)
error: failed to push some refs to 'https://github.com/hmc-cs70-spring2017/Homework-03_cricket_orca.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

**A:** This is a "merge conflict". These typically happen when you forget to pull before you begin working. In other words, you were working on some older versions of the files and made changes that conflict with the versions saved on GitHub. This [article](https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/) should help you resolve the conflict. While you're working on the merge conflict, keep track of all the command you use and their outputs. That way, if the article doesn't help, you'll be able to tell us what you tried and we'll be better able to troubleshoot.


### Q: For some reason the markdown math doesn't seem to work on GitHub's interface. I checked that our code generated the correct images of equations on a different platform; should we just leave it that way?

**A:** You'll need to select URL Encoded (rather than the default HTML Encoded).


### Q: Are the materials (wiki page etc.) on GitHub going to stay there past this year, or will they get taken down? 

**A:** Yes, the materials will stay posted. 


### Q: I committed using the wrong name! What do I do? 
**A:** This isn't a huge deal, but if you'd like to fix it, reconfigure git to use the proper author:
```
git config --global user.name "hmc-phoenix-s18"
git config --global user.email "email@g.hmc.edu"
```
#### If one commit is wrong
```
git commit --amend -C HEAD --reset-author
git push --force
```
[Source](https://stackoverflow.com/questions/41349644/commit-with-wrong-username-to-github)
#### If many commits are wrong
Identify the last good commit, either by looking at commit history on the GitHub website or by scrolling through the output of
```
git log
```
Get the hash of this commit (should look like a string of gibberish) and then run
```
git rebase -i 36d99fdd9de21d97d2666a9249c69724b046b7bc -x "git commit --amend --reset-author -CHEAD"
```
It'll open a text editor; save the file. 
```
git push --force
```
[Source](https://stackoverflow.com/questions/4981126/how-to-amend-several-commits-in-git-to-change-author)
### Q: We've accidentally made changes on two different computers. What do we do?
**A:** Commit and push computer A's changes. \
On computer B, commit changes, then pull. This will automatically attempt to merge. If there are conflicts, resolve them. Now make sure everything is committed and push from B. \
Make sure to pull changes on A when you're done. 
This part of the glossary defines less common git/GitHub-related terms and terms that you may encounter when searching through GitHub documentation but are not necessary to understand to complete CS70 assignments. 

(Some definitions were taken from [https://help.github.com/articles/github-glossary/](https://help.github.com/articles/github-glossary/)).


**Commit id** - a unique number that is associated with the changes made in a commit. You will need to use this number to refer to a commit in the future.  

**Config[uration]** - a collection of settings, such as the text editor used for writing commit messages, in git. You can adjust these settings with the command `git config`, but you will need to run `git config` on each machine you work on for the settings to be active on that machine. 

**Diff** - the difference between two commits, or two sets of saved changes. The diff will visually describe what was added or removed from a file since its last commit.

**Init** - a function you use to create a new repo. You will not need this function in CS70 because you will begin each assignment not by creating a new repo but by cloning a starter repository from your professors. 

**Insertion** - a line that was added to a file. Git will tell you how many insertions were made each time you commit your changes. 

**Merge conflict** - what occurs when you try to combine two different sets of changes to the same parts of a repo. For example, perhaps you push some changes on line 42 of your code to github. Then, your friend edits line 42 on their local copy without pulling your changes first. When your friend tries to push their changes, a merge conflict will occur, because github can tell that your friend edited an earlier version of the repo, and that their changes affect the same part of the repo as yours. When a merge conflict occurs, github will show you all versions of the conflicting lines and ask you which changes you want to keep. Nothing will be overwritten unless you tell github to do so. In the line 42 example, you would choose whether you want github to save your changes to line 42 or your friend’s changes to line 42. 

**Rollback** - to revert to an earlier version of your repository. You may want to roll back your code if you have made several mistakes in a current version of your repository.





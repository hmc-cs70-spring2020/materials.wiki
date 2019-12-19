This part of the glossary defines common git/GitHub-related terms that you will definitely encounter in the course of your work for CS70. 

(Some definitions were taken from [https://help.github.com/articles/github-glossary/](https://help.github.com/articles/github-glossary/))


**Add** - to put changes to a repository in the queue to for git to save. You must run the command `git add [filename]` to queue the changes in a file for saving. The file is queued as it is at that moment, which means that if you change the file again after adding you need to re-add the file so that the most recent changes will be queued. 

**Branch** - a parallel version of a repository that is still contained within the original repository. Branches are used to keep certain parts of code (such as new features or bug fixes) separate from stable code. Changes made to one branch of a repository are not automatically added to another branch, but they can be easily merged with another branch once you have finished testing them. You will not need to create branches in CS70, but you will need to switch from the “master” to the “develop” branch.

**Clone (verb)**  - to copy a remote repository in its entirety and store the the copy locally on your computer.

**Clone (noun)** - A clone is a copy of a repository that lives on your computer instead of on a website's server somewhere. Changing the clone does NOT change the original repository.

**Commit (verb)** - to tell git (not github!) to save your most recent changes (i.e. current version) of a repo locally. 

**Commit (noun)** - a version of (set of changes to) a repo that is saved locally (e.g. “The second commit contains all the work we did on the second task.”).

**Commit message** - a message written by you that describes the changes made to the repository when you commit (e.g. “Added header file” or “finished writing function 1”).

**Develop** - a secondary branch of a repository, designed to keep code you’re developing separate from the already-working or original code.

**Git** - a version control system (a program) that you run from the command line on terminal in your computer. 

**Github** - a website that acts as a wrapper for git.

**Issue** - a suggested improvement, task, or question related to the repository. You can view issues by navigating to the main page of a repository on GitHub and clicking the “(!) Issues” tab located just under the repository name. Each issue contains its own discussion forum on GitHub, and can be labeled and assigned to a user. In CS70, your tasks for each assignment will appear as issues on your repository. 

**Local** - stored in your home directory on Knuth or in your directory of choice on another computer. You can change local files or repositories by navigating to your home directory and adding, deleting, or changing material. 

**Markdown (md)** - the style in which GitHub readmes, comments, and issues are written.

**Master** - the main branch of a repository, containing the original code or the already-working code. Most of your work in CS70 will be done NOT to the master branch but to the develop branch.

**Origin** - the source of a cloned repository. If you change a clone, the origin remains unchanged. 

**Pull** - to download the current copy of a repository from the cloud and save it locally. You should do this at the beginning of every work session.

**Pull request** - a message asking the owner and collaborators of an origin repository to accept your changes to a clone (or a branch) of that repository. This is how you will submit your code in CS70. 

**Push** - to tell GitHub to save your most recent changes to a repository in the cloud, accessible through your personal GitHub account.

**Readme** - a file that provides information about a repository. You should typically read the README before looking at or editing the other files in a repository.  

**Remote** - stored in the cloud and accessible through the GitHub website. You can view remote repositories and files, but you cannot change them.

**Repo[sitory]** - a collection of files that share a change log and a list of people who can access them. Typically, all the files associated with one project will be located in a single repository. You can think of a repository as a folder or a directory that you access with a computer. 

**Status** - gives an update on the changes in your local repository. Running the command `git status` will tell you whether you have changes, whether you have changes that are ready to be pushed, and how different your local repository is from its origin. 

**Staged** - refers to changes that git will commit the next time the command `git commit` is run. Changes become staged when you add the changed file with the command `git add [filename]`. 

**Unstaged** - refers to changes that git will NOT commit the next time the command `git commit` is run. All changes are unstaged until you tell git to care about them with the command `git add [filename]`. 

**Version control system** - something that keeps track of changes to files and the timing of those changes. 

**Visual studio code** - a text editor on the lab Macs that you can use to write your CS70 Code.

**Working directory** - the folder that you are currently in. 



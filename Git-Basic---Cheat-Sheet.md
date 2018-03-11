# Git Basic - Cheat Sheet

Git is distributed repository.

### Create a git base in local
* `git init`    
This will create a ".git" directory in the current directory. By removing .git directory can remove the git tracking.

### Clone a remote project to local.       
This will get the all project files/directories from the git server.       
`git clone <url>`  -> this clone the project to local in current folder.

### Pull changes from remote server.        
This is get the latest changes of the project from remote server.       
`git pull origin <branch>`

### Get git status 
`git status`

### Create a set of files/directories which don't want git to track
For that we can add a _"gitignore" _file and add the list files/directories which don't want git to track. A sample file below.     
 `.xmls`      
 `.xmls-bulk`

### Add files to staging area from local to push the changes to server.      
`git add -A ` -> Add all modified files in local directory to staging area.     
`git add <filenames>`  -> Add only specified file names to staging area

### Remove files added to staging area.     
`git reset`  -> remove all files added to staging area.    
`git reset <filenames>`  -> remove only files mentioned from staging area.    

### Commit changes added to staging area    
While commit we add changes with comments.      
`git commit -m "Commit comment"`

### Create a new branch in local           
`git checkout -b <new_branch_name>`       
This create a new branch and checkout the same

### Checkout remote branch
First `git fetch` , will fetch all remote branches.     
Then `git checkout <branch> <remote-branch>`.       
Make sure in correct branch, then `git pull`.         

### Get git repo remote details     
`git remote -v`  -> this print the remote got repo details with URL.

### Get git branch details    
`git branch ` -> print current local git branch the project      
`git branch -a`  -> print all git branches of the project, both local and remote

### Push the changes to git remote server.
After adding changes to staging area and committing the changes with comment, run push command to make the changes to remote server.       
It is recommend to pull the changes from remote server before pushing the changes to server if multiple people are working on same project.       
`git push origin <branch>`

### Merge changes to master branch.    
Follow below steps to merge the feature changes to master branch.
* Push the latest feature changes to remote server.
* Checkout local master branch.
* Pull master branch from remote server.
* Merge feature branch change to master. `git merge <feature-branch>`.
* Push the master branch to remote server.


### To get the log from current branch.        
`git log`  -> this print log details about all local commit made to the branch
 
### Git set basic config details.      
`git config --global user.name "Sonish Balan"`    
`git config --global user.email ""`     

### Remove file from remote repo
Following command help to remove file from remote repo once local file is deleted.       
`git rm <filename`>

### Remove file from local repo and keep local copy.      
`git rm --cached <filename>`         

# Best way to switch between branches without loosing the changes (`stash`)     
[YoTube - https://youtu.be/KLEDKgMmbBI](https://youtu.be/KLEDKgMmbBI)

## Want to save local changes in branch before switching to another branch.     
`git stash save "<comment>"`       

## List all stashed changes in current branch.            
`git stash list` - This list all stashed changes, each will have a stash ID.     

## Bring a stashed change without deleting stashes.       
`git stash apply <stash_id>`  - stash_id can be found from stash list along with stash comment.     

## Bring a stashed change by deleting stashes.    
`git stash pop` - Bring latest stashed change to current branch and this will delete the latest stash from the list.

## Drop a stashed change from stash list.      
`git stash drop <stash_id>`

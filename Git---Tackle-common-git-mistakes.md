# Git - Tackle common git mistakes

## Fix wrong commit message      
`git commit --amend -m "new commit message"`
This will update the commit message, commit log will show previous commit message is updated. But this will update the commit history as well, _this method is not recommended when a project is modified by multiple people._

## Overwrite/exclude local changes     
Best way to do this is by doing `git checkout <filename>`

## Reset current branch to one of previous check in.     
You did multiple check in to a branch, want to go back to a specific check in, follow below steps.
1. Get the check in ID from git log which to reset. `git log` , and grab the check in ID
2. Run git reset, which have 3 options       
   a. **Default reset** -reset to specified previous check in, **keep the recent changes in working directory**, so you can do another  check in with those changes.       
      `git reset <check_in_ID>`       
   b. **Soft reset** - reset to specified previous check in, **keep the recent changes in staging area**, so you can do another  check in with those changes.          
      `git reset --soft <check_in_ID>`             
   c. **Hard reset** - reset to specified previous check in, **discard all the recent changes**        
      `git reset --hard <check_in_ID>`       

## Add file to recent check in.            
To add left out file to recent check in, after this git log shows new files are part of single check in, but this will be updated in history.
1. add file to staging area (`git add <filename>`)
2. amend the commit `git commit --amend`

## Move one of the recent commit from one branch to another branch.       
Lets say you have two branches (BranchA and BranchB) in a project and you accidentally checked in to a BranchB and want to move that check in to BranchA. Follow below steps to do this by git using cherry-pick.      
1. Get check_in_id which you want to move from BranchB, use `git log`       
2. Checkout BranchA. `git checkout BranchA`        
3. Run following command to move the check in to Branch, `git cherry-pick <check_in_id>`       






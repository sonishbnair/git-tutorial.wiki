## Git merge .      
Assume we have two branches, _master_ and _develop_; want to merge changes in develop to master. Follow below steps to merge changes to master.

* Make sure on _devlop_ branch         
* `git merge master`             
* `git checkout master`        
* `git merge develop`     
* `git push origin master`           

## Git rebase .     
Assume we have two branches, _master_ and _develop_; want to rebase changes in develop to master. Follow below steps:       
* `git checkout develop`      
* `git rebase master`         
* `git checkout master`       
* `git merge develop`

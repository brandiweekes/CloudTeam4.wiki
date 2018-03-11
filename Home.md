Welcome to the CloudTeam4 wiki!

## This repository is setup using the following GitFlow:

-`master` branch is protected and requires a code review before any push is approved

-`develop` branch is the default branch and is branched off of `master` 
>_//check that develop branch is your current branch_   
git status   

>_//the output should look like this:_   
On branch develop   
Your branch is up-to-date with 'origin/develop'.   
   


-branch your `feature` branch from `develop` branch
>_//check that develop branch is your current branch_   
git status   
_//create your feature branch, naming is important (ex: joe/client)_   
git checkout -b [name/feature]   
_//now push your newly created branch to origin_   
git push origin [name/feature]

-commit locally to your `feature` branch
>git add [your .cs file(s)]    
git commit -m "[insert your short message here]"

-only push to `feature` branches when you want to commit your work
>git push origin `[name/feature]`

-if you need something that someone else worked on, pull their `feature` branch
> _//make sure your `name/feature` branch is checked out first! (you should be in your `name/feature` branch)_   
 git pull `[name/feature that you want stuff from]`


-make a pull request to merge your `feature` branch to `develop` branch when your feature is complete (code review is not required)

-at Milestone check days, we will merge `develop` branch into `master` branch   
   

Pull from master (or another branch which you want to work off of, try to base everything off of master)

Create a new local git branch: git checkout -b "new-branch-name"

The new branch name should be "owner-feature"   where owner is the main contributor to the branches name.  If it address a specific feature then feature should be a short description for example "trevor-kfilter".


Once you make your changes you should push your changes up to the repo 
git push --set-upstream origin "new-branch-name"


DO NOT PUSH DIRECTLY TO MASTER!!!!!!

once you are ready to roll your feature in to master merge master into your branch locally, resolve any problems, then push your branch to the public repo. DO NOT PUSH DIRECTLY TO MASTER.  Open a pull request, make sure that your branch passes all of the travis ci tests.  Then ask at least one other person to review you code.  You should also add anyone else who is in charge of a subsystem that interacts with your code changes.  You also add optinal_reviewers if you should like to have other people look at your changes but do not require that they check off your changes before it gets put into master. After all of the required reviewers have checked off your merge request then the original person who made the pull request can merge the code into master.  

Note that this person is now responsible for those code changes. If something goes wrong with your section of code you may get a call at 5:00am to help debug it.  


Do not do a force push before talking to one of the subteam leaders (Trevor Decker, Ian Hartwig) 

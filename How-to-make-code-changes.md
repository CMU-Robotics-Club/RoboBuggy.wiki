Pull from master (or another branch which you want to work off of, try to base everything off of master)

Create a new local git branch: git checkout -b "new-branch-name"

The new branch name should be "owner-feature"   where owner is the main contributor to the branches name.  If it address a specific feature then feature should be a short description for example "trevor-kfilter".


Once you make your changes you should push your changes up to the repo 
git push --set-upstream origin "new-branch-name"


DO NOT PUSH DIRECTLY TO MASTER!!!!!!

#### once you are ready to roll your feature in to master:
1. Merge master into your branch locally
2. resolve any problems
3. Push your branch to the public repo. DO NOT PUSH DIRECTLY TO MASTER. 
4. make sure that your branch passes all of the travis ci tests.
5. Open a pull request
6. Then ask at least one other person to review you code.  You should also add anyone else who is in charge of a subsystem that interacts with your code changes. Add optional_reviewers if you should like to have other specific people look at your changes but do not require that they check off your changes before it gets put into master. 
7. After all of the required reviewers have checked off your merge request then the original person who made the pull request can merge the code into master.  

Note that you are now responsible for those code changes. If something goes wrong with your section of code you may get a call at 5:00am to help debug it.  


Do not do a force push before talking to one of the subteam leaders (Trevor Decker, Ian Hartwig) 
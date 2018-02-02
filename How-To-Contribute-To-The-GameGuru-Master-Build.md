# Overview

In order to ensure the official version of GameGuru remains stable, only one person has been designated with the power to merge branches to the master build and release Steam updates. Anyone selected to collaborate can push changes they have made to this person, and these branches can be tested by anyone who has cloned the repository. Once the branch has been tested and approved, it can be added to GameGuru as a real update.

# Collaboration

Right now we have a core set of collaborators, but if you have a specific task you would like to work on (such as rewriting the LUA system or fixing a bug) then it's best you create a branch from the master and work on it as an 'experiment'. If you are ready to share what you have created, get in touch with Lee Bamber (lee@thegamecreators.com) and make your proposal about the change you want to push to the master branch.

We are being careful who gets added as a collaborator. You will find we bring in collaborators as freelancers for short-term contract work and promote community members who are constantly contributing to GameGuru with quality changes, but if the proposal is good we are happy to consider all levels of participation.

# Notes

When you are a collaborator, you will need WRITE permissions in order to be able to commit, push and make pull requests on the master branch. By default you will get READ permissions and an attempt to commit/push your branch will result in an error message such as:

> git -c diff.mnemonicprefix=false -c core.quotepath=false push -v --tags --set-upstream origin YourName001:YourName001
> remote: Permission to TheGameCreators/GameGuruRepo.git denied to YourName.
> fatal: unable to access 'https://github.com/TheGameCreators/GameGuruRepo.git/': The requested URL returned error: 403
> Pushing to https://github.com/TheGameCreators/GameGuruRepo.git

To get WRITE permissions assigned to your collaborator status, contact lee@thegamecreators.com when you are ready to present your branch for inspection by the community and repository reviewers. It is highly recommended that you test your changes thoroughly to ensure they are clean and that your commit description specifically details the changes. Any commits that vaguely change code across the source code and have no specific purpose are unlikely to be accepted in the short-term which we slowly set up the system to best serve the stability and evolution of GameGuru.

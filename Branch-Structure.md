_All of the below is subject to change and revision -- indeed, this is a new structure, and your input is very much appreciated._

Our project has a number of branches. We have three **main** branches, the special **submission** branch `master`, numerous **feature** branches, some **archival** branches, and some **miscellaneous** branches. The archival and miscellaneous branch types aren't important for most of us; the main branches are very important but won't be used directly by most users; and the submission and feature branches are important for just about everyone submitting code to Github.

#Philosophy
Incomplete features should have their own branch. Features that will be ready for release if they are successfully tested by the team should be merged into the `dev` branch. Admins will merge features that have completed pre-release testing into `beta` or `stable` as appropriate. The `master` branch is kept at code that we are reasonably confident will stay in the mod in the next release, which generally means a few commits after the most recent release.

#The Submission Branch `master`
The `master` branch is where brand new features are submitted. If your code creates a new feature, you should submit your pull request to this branch. If you are adding multiple features, please code them in separate branches and submit these branches through separate pull requests; this enables us to set up the feature branches properly. (See the feature branches section for what counts as a feature.)

Since new features are to be submitted to `master`, when you are ready to code a new feature start by checking out the current `master` branch from the main repository and make your additions from this code.

#The Feature Branches
Each feature has its own branch (except features that were introduced before this branch structure). Changes to existing features should be submitted to the appropriate feature branch. A "feature" should be something like an event chain or an anomaly -- a unit of code that you can't split into sub-parts without breaking it and which is (mostly) independent of other code. 

Since changes to features are to be submitted to the appropriate feature branch, when you are ready to modify a feature start by checking out its feature branch from the main repository and make your changes starting from that code. If you are modifying old code that does not have a feature branch, start from `master` and submit your changes to `master`; the admins will create a new branch for the feature if they accept your pull request.

#The Main Branches
There are three main branches.

The `stable` branch contains the code we plan on releasing as our next "stable" version of the mod on Steam. It should contain code that is ready to go live on Steam.

The `beta` branch contains the code we plan on releasing as our next "beta" version of the mod on the Paradox forums. It should contain code that is ready to go live for beta testing by forum users of our mod.

The `dev` branch contains the code we plan on testing in our developers' games. If the code is ready to show up in multiplayer games we play with each other it should go in this branch.

Pull requests should not be directly submitted to these branches; they should either be submitted to the appropriate feature branch, or to the `master` branch if an appropriate feature branch does not yet exist. (It is preferable to create a new branch from `master` rather than submitting a pull request to `master` if you want a new branch.)

#The Archival Branches
The archival branches mark which code we have previously released, e.g. `v1.4.1` is an archival branch. These branches should not be changed. Some of these are maintained as tags rather than branches.

#The Miscellaneous Branches
There are a few additional branches that serve various purposes. If you have a miscellaneous branch with more than a few commits, consider whether some or all of its code could be merged into a feature branch (the answer might be no, but you should consider it).
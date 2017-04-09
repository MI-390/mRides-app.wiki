![Git Workflow](https://s11.postimg.org/nplpkdq6b/Git_Workflow_MI-390_3.png)

The master branch is only updated with the dev branch when a sprint is finished, to ensure that the master branch always only contains the code that was completed in the previous sprint. 

The dev branch, short for development, is constantly kept up-to-date with the implementation of features, bug-fixes, performance improvements, and code refactoring. Any features implemented have to be developed on a branch that it branched off of the current dev code. Once the feature is ready to merge into dev, the member creates a pull request into dev. In the case where there exist merge conflicts between the feature branch and the dev branch, the member merged dev into the feature branch and merged conflicts on their feature branch instead. Once all conflicts are resolved, the pull request is ready to merge.

Code review is conducted for every pull request. At least one member will perform a review of the pull request to ensure that the feature works, that it follows correct programming practices, and that it doesn’t contain errors. 
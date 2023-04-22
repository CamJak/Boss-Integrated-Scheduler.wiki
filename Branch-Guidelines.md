# Guidelines for creating new branches
These guidelines are important as they will set up how branches should be made, when they should be made, and how to properly format them so that our repo is not cluttered and will be easy for devs to navigate.

## Main
This branch will hold our finished builds that are ready for use.
- All features must be **fully finished**.
- PRs must be tested and approved by **all** lead devs.

A special case for Main is that prior to having a final build available, it is ok to PR a **fully finished** prototype build for demo purposes.

## Dev
This branch holds the development build. This is a build that contains new features compared to main but has not been fully vetted or may require more features to be considered ready for use and deployment.
- All features must be finished as much as possible (it is okay in some cases if features are waiting on a dependency).
- PRs must be approved by **at least one** lead dev (one not contributing to the changes if possible).

## Feature Branches
These branches are for features that are in progress. These are the **only** branches that can be created by devs and will branch off of the Dev branch.
- Must branch off of Dev.
- Must implement a new feature not contained in Dev or Main.
- **Can only PR into Dev**.


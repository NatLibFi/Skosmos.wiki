
# Branches

## Development branches

Development of Skosmos happens on the `master` branch. There may also be feature branches for specific features that are developed in their own branches and then merged to `master` when done. 

## Maintenance branches

Version-specific maintenance branches such as `v0.7-maintenance` are generated around the time of release. Bugs are generally fixed first on the `master` branch and then backported (using `git cherry-pick`) to the most recent maintenance branch. Periodic bugfix releases (e.g. 0.7.1, 0.7.2) are created from the maintenance branch.

# Tags

The `master` branch contains tags such as `v0.7-dev` and `v1.0-dev` which mark the start of a new cycle of development.

The maintenance branch contains version tags such as `v0.7` and `v0.7.1`.

To find out which version is running use the command `git describe --tags`. This will show the most recent tag plus some additional information about the current state of the code you have.


# Branches

## Development branches

Development of Skosmos happens on the `master` branch. There may also be feature branches for specific features that are developed in their own branches and then merged to `master` when done. 

## Maintenance branches

Version-specific maintenance branches such as `v0.7-maintenance` are generated around the time of release. Bugs are generally fixed first on the `master` branch and then backported (using `git cherry-pick`) to the most recent maintenance branch. Periodic bugfix releases (e.g. 0.7.1, 0.7.2) are created from the maintenance branch.

# Tags

The `master` branch contains tags such as `v0.7-dev` and `v1.0-dev` which mark the start of a new cycle of development.

The maintenance branch contains version tags such as `v0.7` and `v0.7.1`.

To find out which version is running use the command `git describe --tags`. This will show the most recent tag plus some additional information about the current state of the code you have.

# Release Process

Steps to perform around a release:

1. Make sure everything is done on the master branch, all issues for the current milestone are closed, documentation is up to date etc. so we are ready for release
2. Make sure you are up to date and on the master branch: `git pull && git checkout master`
3. Make sure package dependencies are up to date: `php composer.phar self-update && php composer.phar update`
4. Create a new maintenance branch and switch to it: `git checkout -b v0.7-maintenance`
5. Commit the Composer state file into the maintenance branch: `git add -f composer.lock && git commit && git push origin v0.7-maintenance`
6. Test that the maintenance branch works in staging: `git pull && git checkout v0.7-maintenance && php composer.phar self-update && php composer.phar update --no-dev && apachectl restart`
7. ...
8. Switch back to the master branch: `git checkout master`
9. Add a tag to mark the beginning of a new development cycle: `git tag -a v1.0-dev -m "mark the start of 1.0 development"`

## Steps to perform a minor release:

1. Check that we are ready for release: no open issues or PRs in the Milestone, all the recently closed issues/PR:s have been tagged with the Milestone (unless there is a good reason not to). All tests must pass under CI.
1. In your own dev environment: Make sure you have the latest `main` branch.  Make sure package dependencies are up to date and installable without any breakage: `php composer.phar self-update && php composer.phar update && npm install`
1. Update the Skosmos version number in `composer.json` to match the upcoming release (i.e. remove the `-dev` suffix) and commit this to the `main` branch (`git commit composer.json -m "set version 3.7 for release"`), create a new tag (`git tag v3.7`) and push both the commit and the tag to GitHub (`git push; git push --tags`)
1. Wait for GitHub Actions CI tests for the new tag/commit to complete, to make sure nothing is broken. Make sure that the build for the tag passes and pushes the Docker image to [Quay.io natlibfi/skosmos](https://quay.io/repository/natlibfi/skosmos?tab=tags&tag=latest). If CI jobs fail due to transient issues, restart them until they pass.
1. Create a new branch "v3.7-maintenance" and push it to GitHub
1. Make a release using the [GitHub Releases](https://github.com/NatLibFi/Skosmos/releases) UI: Use the tag "v3.7", the previous release tag is "v3.6", the title is "Skosmos 3.7", enter the release notes (you can use the Generate release notes button for a starting point), enable the Discussion for the new release, and press Publish
1. Update the Upgrading page with information about how to upgrade to the new release
1. Update the InstallTutorial git clone command to checkout the new release branch
1. Announce the release on [skosmos-users](https://groups.google.com/forum/#!forum/skosmos-users): copy the text from the GitHub release page into a new post
1. In your own dev environment: Switch back to the "main" branch. Update the Skosmos version number in `composer.json` to the next expected version (with `-dev` suffix) and commit to the `main` branch: `git commit composer.json -m "mark the start of 3.8 development"`
1. Push the commit to GitHub: `git push`
1. Add a tag to mark the beginning of a new development cycle: `git tag v3.8-dev`
1. Push the new tag to GitHub: `git push --tags`
1. Adjust milestones: mark the completed milestone as closed and create a new one for the next cycle
1. Adjust issues and PRs: search for open issues and PRs tagged with the closed milestone and move them to the next one (or some other future milestone)
1. In this document, change the version numbers for the next release

## Steps to perform a patch release:

1. Fix any bugs first on the `main` branch using the normal PR/merge process.
1. When a bugfix is ready in `main`, copy it to the current `v3.x-maintenance` branch using `git cherry-pick`. In practice: switch to the maintenance branch and run `git cherry-pick -x <commit-id>` for each commit that was included in the PR. (There are easier ways but this one is the most obvious method. You may want to skip or adjust some commits.)
1. Make sure that PHPUnit and Cypress tests pass locally after all the cherry-picking. Also test the code manually.
1. When you are ready to make a patch release from the maintenance branch, prepare by adjusting the version number in `composer.json` for the new release, commit it (e.g. `git commit composer.json -m "set version 3.6.1 for release"`), create a new tag (e.g. `git tag v3.6.1`) and push both the commit and the tag to GitHub (`git push; git push --tags`)
1. Wait for GitHub Actions CI tests for the new tag/commit to complete, to make sure nothing is broken. Make sure that the build for the tag passes and pushes the Docker image to [Quay.io natlibfi/skosmos](https://quay.io/repository/natlibfi/skosmos?tab=tags&tag=latest). If CI jobs fail due to transient issues, restart them until they pass.
1. Make a release using the [GitHub Releases](https://github.com/NatLibFi/Skosmos/releases) UI: Use the tag you created earler, the previous release tag is the previous release (either patch or minor), the title is "Skosmos 3.x.y", enter the release notes (you can use the Generate release notes button for a starting point), enable the Discussion for the new release, and press Publish
1. Announce the release on [skosmos-users](https://groups.google.com/forum/#!forum/skosmos-users): copy the text from the GitHub release page into a new post
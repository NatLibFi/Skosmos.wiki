Steps to perform a Skosmos 3 alpha/beta release:

1. Make sure package dependencies are up to date and installable without any breakage: `php composer.phar self-update && php composer.phar update && npm install`
1. In your own dev environment: Make sure you have the latest `main` branch. Update the Skosmos version number in `composer.json` to match the upcoming release (i.e. remove the `-dev` suffix) and commit this to the `main` branch (`git commit composer.json -m "set version 3.0 for release"`), create a new tag (`git tag v3.0`) and push both the commit and the tag to GitHub (`git push; git push --tags`)
1. Create a new branch "v3.0-maintenance" and push it to GitHub
1. Wait for GitHub Actions CI tests for the new tag/commit to complete, to make sure nothing is broken. (The build for the tag should pass and push the Docker image to [Quay.io natlibfi/skosmos](https://quay.io/repository/natlibfi/skosmos?tab=tags&tag=latest))
1. Make a release from the maintenance branch using the [GitHub Releases](https://github.com/NatLibFi/Skosmos/releases) UI: Tag version "v3.0", target branch is `v3.0-maintenance`, the previous release tag is "v3.0-beta.2", the title is "Skosmos 3.0", enter the release notes (you can use the Generate release notes button for a starting point), (set it as pre-release,) and press Publish
1. Announce the release on [skosmos-users](https://groups.google.com/forum/#!forum/skosmos-users): copy the text from the GitHub release page into a new post
1. In your own dev environment: Switch back to the "main" branch. Update the Skosmos version number in `composer.json` to the next expected version (with `-dev` suffix) and commit to the `main` branch: `git commit composer.json -m "mark the start of 3.1 development"`
1. Push the commit to GitHub: `git push`
1. Add a tag to mark the beginning of a new development cycle: `git tag v3.1-dev`
1. Push the new tag to GitHub: `git push --tags`
1. Adjust milestones: mark the completed milestone as closed and create a new one for the next cycle
1. Adjust issues and PRs: search for open issues and PRs tagged with the closed milestone and move them to the next one (or some other future milestone)
1. In this document, change the version numbers for the next release
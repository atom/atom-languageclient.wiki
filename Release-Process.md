## Steps

1. Pull down the latest changes from `master` 
1. Edit [CHANGELOG.md](https://github.com/atom/atom-languageclient/blob/master/CHANGELOG.md) to add relevant release notes for changes since the previous release with a corresponding `## N.N.N` section header
1. Add and commit CHANGELOG.md with message "Updated CHANGELOG for [version in format N.N.N]"
1. Run `npm run test` and verify that no tests failed
1. Run `npm run flow` and verify that there are no errors
1. Run `npm version [version type]` where the version type is `major`, `minor`, or `patch` depending on the [semantic versioning](https://semver.org) impact of the changes
1. Run `git log -1` and make sure a commit was made for the new version (double-check version in package.json if you like)
1. If all looks good, run `npm publish` to publish the package
1. Run `git push --tags` to push the new version tag to GitHub
1. Go to the atom-languageclient [tags page](https://github.com/atom/atom-languageclient/tags) and click "Add Release Notes" for the tag corresponding to the release you just published
1. Paste the contents of your new CHANGELOG.md section, sans version header, into the "Describe this release" box
1. Click the "Publish release" button
1. :tada: 
### Releasing a new version

Making artifacts for a new release is automated within RedHat's internal CI servers.

1. Create a PR to update the version. Using the helper script [scripts/bump-version.sh](https://github.com/redhat-developer/odo/blob/main/scripts/bump-version.sh) update the version in the following files:
  - [pkg/version/version.go](https://github.com/redhat-developer/odo/blob/main/pkg/version/version.go)
  - [Dockerfile.rhel](https://github.com/redhat-developer/odo/blob/main/Dockerfile.rhel)
  - [scripts/rpm-prepare.sh](https://github.com/redhat-developer/odo/blob/main/scripts/rpm-prepare.sh)
2. Merge the above PR.
3. Once the PR is merged, [create a new GitHub release](https://github.com/redhat-developer/odo/releases/new), by choosing the new tag name. Doing so will create and push the new Git tag for the version.
4. Update the release description (changelog) on GitHub. For this, you will need a personal access token from GitHub (to overcome potential rate limit issues). If not already done, [generate a GitHub personal access token](https://github.com/settings/tokens/new?description=odo%20changelog%20generator), and note the token. You don't need to select any special scope.
   Run the script below to get the baseline template of release changelog:
  ```shell
  GITHUB_TOKEN="<personal_access_token_generated_before>" \
    ./scripts/changelog-script.sh ${PREVIOUS_VERSION} ${NEW_VERSION}
  ```
5. This generates a `./release-changelog.md` file in the repo. You will need to include the content of this file in the description of the GitHub release. You might need to manually review the generated changelog file.

6. Update the Homebrew package:
  * Check the commit ID for the released tag, e.g.: `git show-ref v3.0.0`
  * Create a PR to update the `odo-dev` formula in [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) repo (mainly `:tag` and `:revision` fields in [odo.rb](https://github.com/Homebrew/homebrew-core/blob/master/Formula/odo-dev.rb)).

7. Create a PR to update the [`build/VERSION`](https://github.com/redhat-developer/odo/blob/main/build/VERSION) file with the latest version number.
8. Create a PR with a blog post. See [this wiki page](https://github.com/redhat-developer/odo/wiki/Documentation:-Contributing). If needed, update the versions labels in the [`docusaurus.config.js` file](https://github.com/redhat-developer/odo/blob/main/docs/website/docusaurus.config.js#L133-L145) 
9. After the blog post, ideally the CHANGELOG in the release should be the same as the blog post. This is an example of a good release changelog: <https://github.com/redhat-developer/odo/releases/tag/v2.0.0>


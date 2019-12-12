# Pre-requisites:

* You must have a [GitHub Personal Access Token](https://github.com/settings/tokens) with the `repo`, `read:packages`, and `write:packages` scopes.
* You should be logged in to NPM:
  1. Run `npm login --registry=https://npm.pkg.github.com`
  2. For the username prompt, enter your _GitHub_ account name.
  3. For the password prompt, enter the value of the Personal Access Token.
  4. For the email address, enter your account's _public_ email address.
* The branch you are building from (usually either develop or a feature branch) should be up-to-date with all desired changes/PRs.

# Steps

1. Create an empty directory.
2. `git clone https://github.com/NCIOCPL/clinical-trials-search-app`
3. `cd clinical-trials-search-app`
4. `git checkout BRANCH_NAME` where `BRANCH_NAME` is the branch you are building from.
5. `git checkout -b release/vX.YY.ZZZ`
   * `X.YY.ZZZ` is the version you are creating. e.g. `0.12.4`.
   * Please do not use `X.YY.ZZZ` literally or we _will_ laugh at you.
6. Verify that the `version` property in `package.json` reflects the previous version.
   * So, if you're building `v0.12.4`, then the version property should have the value "0.12.3".
7. Update the version by running `npm version VERSION`.
   * Depending on the which part of the version number is changing, `VERSION` will be one of the values, `major`, `minor`, or `patch`.
   * This command will create a new commit. You may use `git log` to verify that it succeeded.
8. `git push -u origin BRANCH_NAME`
9. `npm run test`
   * If you are prompted whether to run all tests, **STOP**. Something is wrong.
     You should have be doing these steps in a brand new clone.
   * If the tests fail, **STOP**. Something is wrong. Tests should have been working in the feature
     branch before you started the build.
10. `npm run build`
11. `npm publish`
12. Go to [the repo's package tab](https://github.com/NCIOCPL/clinical-trials-search-app/packages) and verify that the package has been published with the new version number.
13. `cd ..`
14. `rm -rf clinical-trials-search-app`
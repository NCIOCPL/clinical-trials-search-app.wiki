# Run the Clinical Trials Search application locally

## Pre-requisites

* You must have a [GitHub Personal Access Token](https://github.com/settings/tokens) with the `repo`, `read:packages`, and `write:packages` scopes.
* You should be logged in to NPM:
  1. Run `npm login --registry=https://npm.pkg.github.com`
  2. For the username prompt, enter your _GitHub_ account name.
  3. For the password prompt, enter the value of the Personal Access Token.
  4. For the email address, enter your account's _public_ email address.
* Node 12
  * If you're using [nvm](https://github.com/nvm-sh/nvm), you can run `nvm use 12`
* A [Clinical Trial Search API key](https://clinicaltrialsapi.cancer.gov/signin)

# Steps

1. Create an empty directory.
1. `git clone https://github.com/NCIOCPL/clinical-trials-search-app`
1. `cd clinical-trials-search-app`
1. `git checkout BRANCH_NAME` where `BRANCH_NAME` is the branch you are building from.
1. `<<<Some undefined configuration steps>>>`
1. `npm ci`
1. `npm start`
1. Browse to http://localhost:3000/about-cancer/treatment/clinical-trials/search
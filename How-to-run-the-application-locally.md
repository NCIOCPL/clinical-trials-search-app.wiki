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
1. Make any needed configuration changes:
   * Print service:
     * In `public/index.html`, change the value of `printCacheEndpoint` to the server you'll be using.
     * In `src/index.js`, change the value of `printCacheEndpoint` to the server you'll be using.
     * In `src/views/ResultsPage/PrintModalContent.jsx`, find the line
       ```javascript
       window.location.href = `https://www.cancer.gov/CTS.Print/Display?printid=${data.printID}`;
       ```
       and change it to
       ```javascript
       window.location.href = `https://www-blue-dev.cancer.gov/CTS.Print/Display?printid=${data.printID}`
       ```
1. `npm ci`
1. `CTS_API_KEY=YOUR_API_KEY npm start`
   * At this point, npm will remain running. If you need to run other commands, open a new terminal window.
1. Browse to http://localhost:3000/about-cancer/treatment/clinical-trials/search
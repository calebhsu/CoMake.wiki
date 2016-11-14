The following is a set of guidelines for development purposes.

## Installation
   1. Install [Git](https://git-scm.com/) and [NodeJS](https://nodejs.org/en/)
   2. After cloning, install dependencies

      ```
      $ npm install
      ```
   3. Run development server

      ```
      $ npm start
      ```

## Testing

## Pushing
   1. Review your own code!
      - [ ] console.logs
      - [ ] unused variables
   2. Check changes out on new branch

      ```
      $ git checkout -b yourBranchName
      ```
   3. Merge with dev branch

      ```
      $ git checkout dev
      $ git pull                                                               // get latest changes
      $ git checkout yourBranchName
      $ git merge dev                                                          // I think this will work, just guessing
      ```
      * fix any merge conflicts
   4. Run tests

      ```
      $ npm test
      ```
      * if they pass, run the linter

      ```
      $ placeholder for however you run it
      ```
   5. Push to new remote branch

      ```
      $ git push origin yourBranchName
      ```
   6. Open new pull request
      * Assign file owner to it
      * Make sure it's on the `dev` branch
      * Fix things if tests aren't passing -- visit the [CoMake TravisCI page](https://travis-ci.org/calebhsu/CoMake) for more details
       
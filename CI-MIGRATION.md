# CI Migration: Enforcing the Shared ESLint and Prettier Standard

This guide covers moving from local-only linting to a Jenkins check that marks builds UNSTABLE when code breaks the standard. It starts from nothing and assumes the shared package `@jnj/eslint-config` is in the company Bitbucket repo.

## Goal

- Developers see violations in their editor and terminal.
- Jenkins runs the same checks on every build.
- A lint or formatting violation makes the build UNSTABLE (yellow), not FAILURE (red). Builds still produce artifacts.
- Installation failures still fail the build. Only lint and format results are downgraded.
- Later, the lint stage can be changed to FAILURE, which blocks the build.

## Prerequisites

- The shared config repo is in Bitbucket at `sourcecode.jnj.com/projects/ASX-JLNQ/repos/eslint-config`.
- The repo has a tag `v1.0.0`.
- Jenkins can reach Bitbucket over HTTPS.
- A Jenkins credential exists for Bitbucket access. Create it as a "Username with password" credential, using a read-only Bitbucket HTTP access token as the password. Give it the ID `bitbucket-eslint-config`. Clean Jenkins agents need this credential to run `npm ci`, because the shared package is installed from a private Git repo.
- Each project has a committed `package-lock.json`. The Jenkins stage uses `npm ci`, which requires it.
- Node.js 18 or newer and Git are installed on the Jenkins agent.

## Phase 1: Publish the shared config

1. Confirm the package name, license, and scope in `package.json` and `index.js`. The scope must match the `extends` value used in projects (`@jnj`).
2. Replace the `UNLICENSED` placeholder in `package.json` with the license your company approves.
3. Push the five files to the Bitbucket repo: `.gitignore`, `README.md`, `index.js`, `package.json`, `prettier.config.js`. This guide is internal documentation and stays out of the package repo.
4. Tag the release: `git tag v1.0.0 && git push origin v1.0.0`.
5. Confirm the install works from a machine outside your project:

   ```bash
   mkdir /tmp/config-check && cd /tmp/config-check && npm init -y
   npm install "git+https://sourcecode.jnj.com/scm/asx-jlnq/eslint-config.git#v1.0.0"
   ```

   Replace the URL with the HTTPS clone URL from Bitbucket's Clone button if it differs.

## Phase 2: Pilot on one project

Pick one React and Node.js repo that is active but not critical.

1. Install the shared config and tools:

   ```bash
   npm install --save-dev "git+https://sourcecode.jnj.com/scm/asx-jlnq/eslint-config.git#v1.0.0" eslint@8 "prettier@^3"
   npm install react react-dom   # only if the project has React code
   ```

2. Create `.eslintrc.json`:

   ```json
   { "root": true, "extends": ["@jnj"] }
   ```

3. Add to `package.json`:

   ```json
   "prettier": "@jnj/eslint-config/prettier.config.js",
   "scripts": {
     "lint": "eslint . --ext .js,.jsx --max-warnings 0",
     "lint:fix": "eslint . --ext .js,.jsx --fix",
     "format": "prettier --write .",
     "format:check": "prettier --check ."
   }
   ```

4. Delete any existing `.prettierrc*` file, so only one Prettier config is active.
5. Add `.vscode/settings.json` with format-on-save and ESLint validation.
6. Run the fixes:

   ```bash
   npm run lint:fix
   npm run format
   npm run lint
   ```

7. Review the diff. Fix the remaining violations by hand.
8. Confirm the local lint result is clean before moving on.

## Phase 3: Add the Jenkins stage

Add this stage to the project's `Jenkinsfile`. Installation runs outside `catchError`, so a failed install still fails the build. Only the lint and format checks are downgraded to UNSTABLE:

```groovy
stage('Lint') {
  steps {
    withCredentials([usernamePassword(credentialsId: 'bitbucket-eslint-config',
                                      usernameVariable: 'BB_USER',
                                      passwordVariable: 'BB_TOKEN')]) {
      sh '''
        git config --global credential.helper '!f() { echo username=$BB_USER; echo password=$BB_TOKEN; }; f'
        npm ci
      '''
    }
    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
      sh 'npm run lint'
      sh 'npm run format:check'
    }
  }
}
```

How it works:

- The `withCredentials` block gives Git the Bitbucket token, so `npm ci` can fetch the shared package on a clean agent. The token is masked in the console log.
- `npm run lint` exits with code 1 when there are errors or warnings, because of `--max-warnings 0`.
- `catchError` turns a lint or format failure into UNSTABLE. The rest of the pipeline still runs.
- Without `--max-warnings 0`, warnings would pass silently. Keep the flag.

Place the stage after checkout and before build and test, so it runs early.

## Phase 4: Verify the UNSTABLE behavior

Do this in a throwaway Jenkins job or a copy of the pipeline, not in production:

1. Add a file with a deliberate violation, such as `var x = 1;`. Confirm the Lint stage shows yellow and the overall build is UNSTABLE.
2. Remove the violation and confirm the build returns to SUCCESS.
3. Break the Bitbucket credential on purpose, such as by using a wrong token. Confirm the build is FAILURE, not UNSTABLE. This checks that installation errors aren't downgraded.

Do not skip these checks. Jenkins versions differ in how they report `catchError`, and this confirms your server behaves as expected.

## Phase 5: Optional violation report in Jenkins

To show violations in the Jenkins UI instead of only the console log, install the **Warnings Next Generation** plugin. Then have the lint stage write an ESLint JSON report, and publish it:

```groovy
sh 'npx eslint . --ext .js,.jsx -f json -o eslint-report.json || true'
recordIssues(tools: [esLint(pattern: 'eslint-report.json')])
```

Enable this only after Phase 4 passes. The `|| true` keeps the report step from failing the stage, so the `npm run lint` check above still controls the UNSTABLE result.

## Phase 6: Roll out to other repos

1. Apply Phases 2 and 3 to each repo, one at a time, starting with the least critical.
2. For each repo, check that the lint result matches the pilot.
3. Keep a list of repos and their status, so you know which ones are compliant.

For many repos, a script can copy the config files and Jenkins stage into each one. Review each change before pushing.

## Phase 7: Promote to hard failure (later)

When the violation count is zero across repos and the team is comfortable, make lint violations fail the build. Keep `npm ci` outside any `catchError` wrapper, and remove the wrapper from the checks:

```groovy
stage('Lint') {
  steps {
    withCredentials([usernamePassword(credentialsId: 'bitbucket-eslint-config',
                                      usernameVariable: 'BB_USER',
                                      passwordVariable: 'BB_TOKEN')]) {
      sh '''
        git config --global credential.helper '!f() { echo username=$BB_USER; echo password=$BB_TOKEN; }; f'
        npm ci
      '''
    }
    sh 'npm run lint'
    sh 'npm run format:check'
  }
}
```

Do this per repo, not all at once.

## Rollback

If the lint stage causes problems, such as false positives or a broken Jenkins agent:

1. Remove the stage from the `Jenkinsfile`, or wrap the checks with `catchError` as in Phase 3.
2. Revert the config package to the previous tag in each repo's `package.json`.
3. Tell the team in the chat channel what was rolled back and why.

## Maintenance

- Changes to the standard go through pull requests to the shared config repo.
- Release a new tag for each change, and update repos on their own schedule.
- Rotate the Bitbucket access token on your company's schedule, and update the Jenkins credential when you do.
- Review the upstream Airbnb config each time you bump versions. Airbnb may add rules that need overrides.

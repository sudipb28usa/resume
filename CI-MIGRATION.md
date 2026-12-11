# CI Migration: Enforcing the Shared ESLint and Prettier Standard

This guide covers moving from local-only linting to a Jenkins check that marks builds UNSTABLE when code breaks the standard. It starts from nothing and assumes the shared package `@jnj/eslint-config` is in the company Bitbucket repo.

## Goal

- Developers see violations in their editor and terminal.
- Jenkins runs the same checks on every build.
- A violation makes the build UNSTABLE (yellow), not FAILURE (red). Builds still produce artifacts.
- Later, the lint stage can be changed to FAILURE, which blocks the build.

## Prerequisites

- The shared config repo is in Bitbucket at `sourcecode.jnj.com/projects/ASX-JLNQ/repos/eslint-config`.
- The repo has a tag `v1.0.0`.
- Jenkins is installed and can reach Bitbucket over HTTPS.
- Each project has a committed `package-lock.json`. The Jenkins stage uses `npm ci`, which requires it.
- Node.js 18 or newer is installed on the Jenkins agent.

## Phase 1: Publish the shared config

1. Confirm the package name, license, and scope in `package.json` and `index.js`. The scope must match the `extends` value used in projects (`@jnj`).
2. Replace the `UNLICENSED` placeholder in `package.json` with the license your company approves.
3. Push the five files to the Bitbucket repo: `.gitignore`, `README.md`, `index.js`, `package.json`, `prettier.config.js`.
4. Tag the release: `git tag v1.0.0 && git push origin v1.0.0`.
5. Confirm the install URL works from a machine outside your project:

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

Add this stage to the project's `Jenkinsfile`. It runs the checks and marks the build UNSTABLE on failure:

```groovy
stage('Lint') {
  steps {
    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
      sh 'npm ci'
      sh 'npm run lint'
      sh 'npm run format:check'
    }
  }
}
```

How it works:

- `npm run lint` exits with code 1 when there are errors or warnings, because of `--max-warnings 0`.
- `catchError` turns that failure into UNSTABLE. The rest of the pipeline still runs.
- Without `--max-warnings 0`, warnings would pass silently. Keep the flag.

Place the stage after checkout and before build and test, so it runs early.

## Phase 4: Verify the UNSTABLE behavior

Do this in a throwaway Jenkins job or a copy of the pipeline, not in production:

1. Add a file with a deliberate violation, such as `var x = 1;`.
2. Run the pipeline.
3. Confirm the Lint stage shows yellow and the overall build is UNSTABLE.
4. Remove the violation and confirm the build returns to SUCCESS.

Do not skip this step. Jenkins versions differ in how they report `catchError`, and this confirms your server behaves as expected.

## Phase 5: Optional violation report in Jenkins

To show violations in the Jenkins UI instead of only the console log, install the **Warnings Next Generation** plugin. Then add an ESLint report step:

```groovy
recordIssues(tools: [esLint(pattern: 'eslint-report.json')])
```

This requires writing the report, for example with `npx eslint . --ext .js,.jsx -f json -o eslint-report.json`, in the lint stage. Enable this only after Phase 4 passes.

## Phase 6: Roll out to other repos

1. Apply Phases 2 and 3 to each repo, one at a time, starting with the least critical.
2. For each repo, check that the lint result matches the pilot.
3. Keep a list of repos and their status, so you know which ones are compliant.

For many repos, a script can copy the config files and Jenkins stage into each one. Review each change before pushing.

## Phase 7: Promote to hard failure (later)

When the violation count is zero across repos and the team is comfortable, change the stage so violations fail the build:

```groovy
stage('Lint') {
  steps {
    sh 'npm ci'
    sh 'npm run lint'
    sh 'npm run format:check'
  }
}
```

Remove the `catchError` wrapper. Do this per repo, not all at once.

## Rollback

If the lint stage causes problems, such as false positives or a broken Jenkins agent:

1. Remove the stage from the `Jenkinsfile`, or wrap it with `catchError` as in Phase 3.
2. Revert the config package to the previous tag in each repo's `package.json`.
3. Tell the team in the chat channel what was rolled back and why.

## Maintenance

- Changes to the standard go through pull requests to the shared config repo.
- Release a new tag for each change, and update repos on their own schedule.
- Review the upstream Airbnb config each time you bump versions. Airbnb may add rules that need overrides.

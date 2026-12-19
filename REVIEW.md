<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/dfAI

## What matters

- The tree is an npm project: `package.json`, `package-lock.json`, `webpack.config.js`, `src/`, `public/` and `model_pruner/`.
- The README names `npm install` and `npm start`; no test command is named.
- A change that adds an npm dependency updates `package.json` and `package-lock.json` together.

## Blocking

- A change that adds an npm dependency without updating `package-lock.json`.
- A change that moves or renames `webpack.config.js` or the `src/` entry without updating `package.json` in the same pull request.

## Accepted

- The README states the license is pending, so the absence of a LICENSE file is the current state, not a defect in a change.
- The README states contribution guidelines are coming soon, so a change that does not follow a CONTRIBUTING document is not a defect.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `npm start` starts the development environment on the change, with its exit code in the PR body.
- The repository names no test command; the PR body records the exact command run and its exit code.

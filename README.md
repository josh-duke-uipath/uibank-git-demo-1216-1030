# ADM Git Branching Demo

UiPath Studio test automation project used to show team version control with Git and GitHub:

- **main** = the released regression suite. Protected: changes arrive only through a pull request with a passing Test Manager check.
- **feature-*** branches = one developer's work in progress (for example `feature-loan-approved`, `feature-loan-declined`). They stay out of main until reviewed.
- **Branch from a branch** = `feature-loan-approved-edgecases` was cut from `feature-loan-approved` and merged back into it.
- **release-1.0-hotfix** = a fix on the older released version, created from history in Studio.

## How the pipeline works

`.github/workflows/tm-pr-tests.yml` runs on every pull request into `main`:

1. Reads `tests/testset.txt` on the branch. If it holds a test set GUID, only that feature's tests run. If it's empty, the full regression set runs.
2. Starts the test set in UiPath Test Manager and polls every 30 seconds.
3. Writes a job summary with pass/fail counts and a link to the Test Manager execution.
4. Fails the check when any test fails, so branch protection blocks the merge.

## Test data

`TestData/*.json` holds UiBank loan inputs per scenario (approved, edge cases, declined).

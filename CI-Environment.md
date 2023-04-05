Continuous Integration is an important component of making Streamlit robust and stable. We are running a lot of tests for every pull request, for `develop` branch, and regularly as scheduled jobs.

# Python tests

## Tested Python versions

Checking whether tests should be run for all supported Python versions, or whether it is enough to check the oldest and latest versions depending on what event triggered the current GitHub Action build to run.

- For `pull_request` event, we test all supported Python versions when at least one of the conditions is met:

  - PR has `dev:full-matrix` label
  - Python dependencies have been modified

  In other cases, we only test the latest and oldest supported Python version  

- For `push` event, we return true when the default branch is checked. In other cases, we only test latest and oldest supported Python version 

- For other events, we only test the latest and oldest supported Python versions.

For details, see: [./github/scripts/build_info.py](https://github.com/streamlit/streamlit/blob/develop/.github/scripts/build_info.py)

## Python dependencies

For each build, a list of all Python dependencies that have been installed is generated, written to a file, and published as an Github artifact. In addition, for successful builds on [`develop`](https://github.com/streamlit/streamlit/tree/constraints-develop) branch, these files are also published on [`constraints-develop`](https://github.com/streamlit/streamlit/tree/constraints-develop) branch. This way, we track a tested and working set of dependencies. The list of dependencies is also called constraint files.

If your build fails due to a new dependency and you're not sure which one exactly, you can see a comparison of your dependencies with the last ones checked in the Github Action logs in the "Diff constraints files" step in your Python build.

## Cypress snapshots

You can use Github Action to update your snapshots, for details see: [Use CI to generate snapshots](https://github.com/streamlit/streamlit/wiki/Running-e2e-tests-and-updating-snapshots#use-ci-to-generate-snapshots).
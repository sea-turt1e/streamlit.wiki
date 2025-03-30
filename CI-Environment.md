Continuous Integration is an important component of making Streamlit robust and stable. We are running a lot of tests for every pull request, for `develop` branch, and regularly as scheduled builds.

# Python tests

## Canary builds

Canary builds are tested on all Python versions and do not use constraints. 
Non-canary builds are tested by default on the oldest and latest Python versions and use constraints files by default.

The type of build depends on what event triggered the current GitHub Action build to run.

- For `pull_request` event, the build is canary when Python dependencies have been modified.
- For `push` event, the build is canary when the default branch is checked. 
- For other events, the build is non-canary.

Build canary can be enforced by workflow inputs parameter e.g. all "Build Release" workflows trigger canary builds.

For details, see: [./github/scripts/build_info.py](https://github.com/streamlit/streamlit/blob/develop/.github/scripts/build_info.py)

## Tested Python versions

Whether tests should be run against all supported Python versions or just checking the oldest and latest version depends on:
- Kind of build: Canary builds always check all Python versions.
- PR labels: If you want to check all Python versions, you can add the `dev:full-matrix` label

## Playwright snapshots

You can use Github Action to update your snapshots, for details see: [Use CI to generate snapshots](https://github.com/streamlit/streamlit/wiki/Running-e2e-tests-and-updating-snapshots#accessing-github-test-results).

![Views](https://api.views-badge.org/badge/st-wiki-cienv)
Generally, e2e tests should be run by CI as opposed to on local development machines due to the length of time they require to run as well as how sensitive they are to small environment changes. In particular, snapshot tests are nearly guaranteed to fail when run on a machine that is not identical to our CircleCI containers due to slight environmental differences causing minute changes to how Streamlit apps are rendered. These changes are virtually undetectable to a human eye but get picked up by [Cypress](https://cypress.io), our e2e testing framework.

# Playwright e2e Tests

As we transition from Cypress to Playwright for end-to-end (e2e) testing, this guide will help you understand the structure and execution of Playwright tests. All Playwright tests are housed in the `e2e_playwright` directory. Each test includes a corresponding Streamlit app script (for instance, `st_dataframe.py`) and a Playwright Pytest file (like `st_dataframe_test.py`). During the test run, the Pytest file will execute the Streamlit script automatically. All the `_test` files are executed automatically in our CI pipeline on every Pull Request (PR).

## Running Tests Locally

To execute all e2e tests locally, use the following command:

> **Note**:
> If you have implemented changes in the frontend, you might also need to run `make frontend-fast` before running the e2e tests.

```bash
make playwright
```

This command runs all tests in the `e2e_playwright` directory concurrently. Screenshot tests will only operate against your local screenshot version, typically found in the `e2e_playwright/__snapshots__/darwin/` folder. This is because our CI pipeline runs on Ubuntu, which may generate slightly differing snapshots. To update screenshots locally, simply delete outdated snapshots in `e2e_playwright/__snapshots__/darwin/` and run `make playwright` once. The initial run may fail due to the absence of screenshots.

## Executing a Single Test Locally

Before running a single test, ensure you have executed `make playwright` at least once and installed all necessary test dependencies. Follow the commands below to run an individual test:

```bash
cd e2e_playwright
pytest name_of_the_test.py -s 
```

> **Note**:
> If you have implemented changes in the frontend, you might also need to run `make frontend-fast` before running the e2e test.

## Debugging Tests

To record traces and videos upon failure, activate this feature via CLI options:

```bash
cd e2e_playwright
pytest name_of_the_test.py -s --video retain-on-failure --tracing retain-on-failure
```

You can find additional CLI options [here](https://playwright.dev/python/docs/test-runners#cli-arguments). Playwright also offers an [interactive debugging mode](https://playwright.dev/python/docs/debug) which can be triggered by running `PWDEBUG=1`:

```bash
cd e2e_playwright
PWDEBUG=1 pytest name_of_the_test.py -s
```

## Accessing Local Test Results

All screenshots are stored in a test-specific folder under `e2e_playwright/__snapshots__/<os>/`. Any missing screenshots will be generated in this location. For any failed e2e tests, additional resources such as videos, differential screenshots, and traces will be housed in `e2e_playwright/test_results/`. The `snapshot_updates` folder contains all screenshots updated during the test run.

## Accessing GitHub Test Results 

Upon completion of every [Playwright E2E Tests workflow](https://github.com/streamlit/streamlit/actions/workflows/playwright.yml), test results will be uploaded and can be accessed from the Artifacts section of the workflow run summary.

<img width="718" alt="image" src="https://github.com/streamlit/streamlit/assets/2852129/3c7f7739-7ced-4d93-b131-9628c83bc49e">

The `playwright_test_results` folder, uploaded only when tests fail, contains data such as videos, differential screenshots, traces, as well as all updated screenshots within the `snapshot_updates` folder.

## Updating Screenshots

To update screenshots, delete all outdated screenshots locally and push the changes to your PR. After the CI workflow completes, you can obtain all updated screenshots from the uploaded workflow artifacts. If the updated screenshots are as expected, push them back to your branch.

## Tips for Test Implementation

- Leverage the [`expect` method](https://playwright.dev/python/docs/test-assertions) for assertions wherever possible.
- For screenshot testing of elements (locator object), utilize the `assert_snapshot` fixture as shown below:
    ```python
    assert_snapshot(element, name="name-of-snapshot")
    ```
- If you aim to test the app with light & dark themes, use the `themed_app: Page` fixture. For all other scenarios, use the `app: Page` fixture.
- If you need to wait for an app run to finish, you can use the `wait_for_app_run(page: Page)` utility method from the `conftest.py` file.
- If you want to run tests in slow-mo, you can specify the [`--slowmo` parameter](https://playwright.dev/python/docs/test-runners#configure-slow-mo). Useful so that you can see what is going on. E.g., to run a test locally in slow-mo with video recording 
    ```bash
    cd e2e_playwright
    pytest name_of_the_test.py -s --video on --slowmo 500
    ```

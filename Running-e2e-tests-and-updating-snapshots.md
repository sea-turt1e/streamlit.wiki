Generally, e2e tests should be run by CI as opposed to on local development machines due to the length of time they require to run as well as how sensitive they are to small environment changes. In particular, snapshot tests are nearly guaranteed to fail when run on a machine that is not identical to our CircleCI containers due to slight environmental differences causing minute changes to how Streamlit apps are rendered. These changes are virtually undetectable to a human eye but get picked up by [Cypress](https://cypress.io), our e2e testing framework.

When making a PR that makes visual changes to Streamlit, however, it is sometimes convenient to be able to run e2e tests and update snapshots locally. We provide details on how to do this below as well as some alternative methods that one can use to update e2e snapshots.

## Running e2e tests using Docker

To facilitate running e2e tests locally in an environment matching the one in CircleCI, we provide a `Dockerfile` that builds an image that mirrors CI. Both [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) must be installed to be able to work with the image. If you're on MacOS, you'll also want to increase the maximum amount of RAM that Docker allows containers to use (via the Docker menu item > Preferences > Advanced) to 4-8GB since webpack uses a lot of memory.

Once prerequisites are installed, the easiest way to get started is to use the provided `make` targets.

```bash
# Build or rebuild the test env image. This normally takes a long time.
$ make build-test-env
# If you get an error 137, you need to up your Docker memory.

# Run the built test env image and open a terminal in it.
$ make run-test-env

# Open additional terminals in a running test env container.
$ make connect-test-env
```

When you have a terminal open within the docker container, snapshots corresponding to a given e2e test can be updated by running the following command:

```bash
# The -u flag tells Cypress to update snapshots.
$ ./scripts/run_e2e_tests.py -u e2e/specs/<name_of_test>.spec.js
```
You can also start the environment and the e2e tests with one command:
```bash
./e2e/run_compose.py ./scripts/run_e2e_tests.py -u ./specs/st_code.spec.js
```

And that's it! The container will write the updated snapshots to your local filesystem, so from there the only things left to do are to commit the updated snapshots and update your PR.

It's also possible to run all e2e tests by not passing a file path to `run_e2e_tests.py`. However, this is generally not recommended due to the length of time it takes to do this in a local environment (vs in CI where parallelization makes a full test suite run much faster).

### Some caveats

Unfortunately, this method of updating snapshots is far from perfect. The main issue with it is that it's quite slow. Both initially building the image as well as running the first e2e test within a container take a significant amount of time, so one of the methods for updating snapshots listed below may be preferable if you only need to update a few snapshots.

Additionally, it's necessary to rebuild the image whenever Python or JS dependencies change, so the expensive initial docker image build is more than just a one-time cost. 

## Other methods for updating snapshots

Depending on the situation, some alternate methods for updating snapshots may be preferable over the "official" one outlined above.

### Use CI to generate snapshots

CircleCI generates snapshots as artifacts for snapshots that don't currently exist, which allows us to have CI generate snapshots for us as follows:

1. Delete all of the snapshots that you want to update, commit the changes, and push the commit to your PR.
2. Wait for CI to finish running.
3. Download the newly generated snapshots from the CI artifacts, check them in, and update your PR again.

### The diffmazing cropper

If the snapshot you need to update has the same dimensions as the old snapshot, `./scripts/diffmazing_cropper.sh` can be used to update it:

1. Download the `.diff.png` file for the failing test from the CI artifacts.
2. Run `./scripts/diffmazing_cropper.sh <path_to_diff_file>`.
3. Check in the updated snapshot and update your PR.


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

<img src="https://github.com/streamlit/streamlit/assets/2852129/2b53b856-2fce-45d1-9a6d-6996719976ad" width="700"/>

The `playwright_snapshots` folder houses all existing and newly generated screenshots. The `playwright_test_results` folder, uploaded only when tests fail, contains additional data such as videos, differential screenshots, traces, as well as all updated screenshots within the `snapshot_updates` folder.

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
    pytest name_of_the_test.py -s --video on --slowmo 1000
    ```

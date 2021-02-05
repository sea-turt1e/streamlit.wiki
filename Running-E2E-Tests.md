# Running all tests

* Run `scripts/run_e2e_tests.sh`. Take a look at the script for more info.

# Running individual tests

* Pass individual `e2e/test/*.spec.js` test files to the script as `run_e2e_tests.sh <test1> <test2> <test3> ...`.
   * Example: `run_e2e_tests.sh e2e/specs/st_markdown.spec.js`.
   * The script automatically spins up a React app server if one isn't running, and runs the corresponding Streamlit app in `e2e/scripts/*.py`.
   * **Note:** The script starts up a React dev server on each run. This takes time. If you plan to run the `scripts/run_e2e_tests.sh` script multiple times (e.g. while developing) we recommend you start a separate running dev server (`cd frontend; yarn start`). The script will detect and reuse your existing instance.

### Manually running one test

* Make sure the frontend has been started, `yarn start` otherwise
* `streamlit run e2e/scripts/foo.py`
* `yarn cy:open` to open the Cypress electron app
* In the `integration` folder click on the corresponding `foo.spec.ts` frontend test file
You can also use `yarn cy:run` to run tests in the "headless" mode.
To run a specific test do `yarn cy:run --spec cypress/integration/examples/core/foo.spec.ts`

# Running the tests using Docker (use this to run Linux on Mac)
By default, Docker limits VMs to 2 GB of RAM. You should increase this to 4 or 8 GB (via the Docker menu item > Preferences > Advanced), because our webpack build eats all the rams.

```
# Build the image
$ make build-circleci

# Start the container
$ make run-circleci

# Open other shells in the container
$ make connect-circleci
```

Then use the container as you would your local environment:
```
# Use venv/bin/streamlit to start streamlit; the docker image doesn't use pipenv
$ venv/bin/streamlit run e2e/scripts/<test.py>

$ cd frontend
$ yarn start
$ yarn cy:run --spec ../e2e/specs/<test.ts>
```
# Update image snapshots
```
# Update a single test:
$ yarn cy:run --spec ../e2e/specs/<test.ts> --env updateSnapshots=true

# Update all tests:
# Edit package.json: "cy:run": "unset NODE_OPTIONS && cypress run --env updateSnapshots=true"
$ yarn cy:run
```
The updated images will end up in your local repo, outside of Docker.

# Device pixel ratio
Image snapshots are namespaced by the device pixel ratio of the machine the tests are run on, with a default of 2.

If your device pixel ratio is not 2, create a cypress.env.json file in the frontend folder with the following content
```
{
  "devicePixelRatio": [your-dpr-here]
}
```
Verify your DPR by putting `window.devicePixelRatio` in your chrome developer console with the page zoomed to 100%.

# Docs
- [Cypress Guide](https://docs.cypress.io/guides/overview/why-cypress.html)
- [Cypress API](https://docs.cypress.io/api/api/table-of-contents.html)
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

### SSH-ing into CircleCI

TODO
Thanks for your interest in helping improve Streamlit! 🎉

**🤓 If you are looking for Streamlit's documentation, go here instead: https://docs.streamlit.io/**

This wiki is for people who want to contribute code to Streamlit. There are also other ways to contribute, such as [reporting bugs](https://github.com/streamlit/streamlit/issues/new?assignees=&labels=bug&template=bug_report.md&title=), creating [feature requests](https://github.com/streamlit/streamlit/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=), helping other users [in our forums](https://discuss.streamlit.io), Stack Overflow, etc., or just being an awesome member of the community!

## Before contributing

**If your contribution is more than a few lines of code, then prior to starting to code on it please post in the issue saying you want to volunteer, and then wait for a positive response.** And if there is no issue for it yet, create it first.

This helps make sure (1) two people aren't working on the same thing, (2) this is something Streamlit's maintainers believe should be implemented/fixed, (3) any API, UI, or deeper architectural changes that need to be implemented have been fully thought through by Streamlit's maintainers, and (4) your time is well spent!

## Style Guide

Check out [Streamlit's style guide](https://github.com/streamlit/streamlit/wiki/Style-Guide). We use [Prettier](https://prettier.io) and [Black](https://github.com/psf/black) to autoformat code on presubmit, but some things go beyond what autoformatters can do. So please take a look!

## How to build Streamlit

### 1. Set up your base environment

#### MacOS

```bash
# Some Apple dev tools (developer.apple.com/downloads)
$ xcode-select --install

# Install Homebrew
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Install the Protobuf compiler, graphviz, database, and virtual environment
$ brew install protobuf graphviz gawk mysql mysql-client unixodbc pipenv postgresql pre-commit
```

**Installing Node JS and yarn**

We recommend that you [manage your nodejs installation with nvm](https://github.com/nvm-sh/nvm#install--update-script).
After following the instructions linked above to install `nvm`, use the following command to install the latest supported node version

```bash
# Install supoort
nvm install
```

**Note:** Node has added Corepack which is a manager of package managers 😱. It supports yarn! You can enable it by running the following:

```bash
corepack enable
```

You may need to `brew install corepack` depending on how you installed node.

**ARM based Macs**

If you are running a MacOS computer running on the new chipsets (e.g. M1), you may hit some trouble installing pyodbc This can be solved by installing `unixodbc` and setting some flags. See [this comment](https://github.com/mkleehammer/pyodbc/issues/846#issuecomment-816166371) for help. We found that it just needs to be set once. Be sure to make sure you have the correct version of unixodbc in the commands.

#### Ubuntu

```bash

# Set up the Yarn repo
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

$ sudo apt-get update

# Install Pyenv for testing multiple Python versions
$ sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
xz-utils tk-dev libffi-dev liblzma-dev python-openssl mysql-client libmysqlclient-dev unixodbc-dev
$ curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash

# Install some other deps
$ sudo apt install graphviz python3-distutils pre-commit

# Install Yarn, pip, Protobuf, npm
$ sudo apt install yarn npm python-pip protobuf-compiler libgconf-2-4
# (libgconf is for our e2e tests in Cypress)

$ pip install pipenv
```

You might need to also install some extra packages. See https://github.com/pyenv/pyenv/wiki/common-build-problems for details.

Probably not needed, but in case you want to update your Node installation:

```bash
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
```

#### Windows

Streamlit's development setup is pretty Mac- and Linux-centric. If you're doing Streamlit development on Windows, we suggest spinning up a Linux VM (you can do this easily with [VirtualBox](https://www.virtualbox.org/), which is free); or working in a Linux Docker image.

Alternately, you can try using Microsoft's WSL ("Windows Subsystem for Linux"), which may work fine, or may result in you slowly dying from thousands of tiny papercuts (these steps were last tested on 2019-11-18):

- [Install WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10), using the Ubuntu image from the Microsoft Store
- [Make sure your WSL supports chmod/chown](https://devblogs.microsoft.com/commandline/chmod-chown-wsl-improvements/).
- [Make sure you have pre-commit installed and it is available on your path](https://pre-commit.com/#install).
- If you have Windows versions of Streamlit build dependencies installed (e.g. Python, nodejs), you may want to consider removing the Windows path from your Linux $PATH, to prevent conflicts.
  - [See the WSL Release Notes](https://docs.microsoft.com/en-us/windows/wsl/release-notes#build-17713) for instructions on editing your wsl.conf file. You'll want to set `appendWindowsPath=false`.
- Follow the [Ubuntu setup instructions above](#Ubuntu), with the following modifications:

```bash
# Install a Python version using pyenv with the `CONFIGURE_OPTS=--enable-shared` flag set:
$ CONFIGURE_OPTS=--enable-shared pyenv install 3.7.5 && pyenv global 3.7.5

# When creating your `pipenv` environment, make sure pipenv uses the Python in your WSL $PATH,
# to avoid pipenv trying to use other Python installations on your machine:
$ pipenv --three --python=`which python`
```

#### Pre-commit hooks
When Streamlit's pre-commit detects that one of the linters has failed,
it automatically lints the files and does not allow the commit to pass. 
Please review the changes after lint has failed and commit them again,
the second commit should pass,
because the files were linted after trying to do the first commit.

But you can run pre-commit hooks manually as needed.

* Run all checks on your staged files by using:
  ```shell
  pre-commit run
  ```
* Run only `isort` check on your staged files by using:
  ```shell
  pre-commit run isort
  ```
* Run only `isort` checks on all files by using:
  ```shell
  pre-commit run isort --all-files
  ```
* Run all checks on all files by using:
  ```shell
  pre-commit run --all-files
  ```
### 2. Grab the code

(You probably already know how to do this, but just in case...)

First fork [the repo](https://github.com/streamlit/streamlit) via the UI on Github and then do the following:

```bash
$ git clone https://github.com/${YOUR_NAME}/streamlit.git
$ cd streamlit
$ git remote add remote https://github.com/streamlit/streamlit.git
$ git checkout develop
$ git submodule update --init
$ git checkout -b ${BRANCH_NAME}
```

### 3. Create a new Python environment

Create a virtual environment for Streamlit using your favorite tool (`virtualenv`, `pipenv`, etc) and activate it. Here's how we do it with `pipenv`:

```bash
$ cd lib
$ pipenv --python 3.8
```

Note that, with `pipenv` this process should be done from within the lib/ directory, which is where the project's `Pipfile` lives.

```bash
$ pipenv shell
```

### 4. (Optional) Install conda and conda-build

If you want to build Streamlit as a conda package on your local machine (needing to do this should be rare), you'll need to install a few extra dependencies so that the `make conda-package` target works.

1. First, install `conda` using your favorite package manager or by following [these instructions](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html). Both `anaconda` and `miniconda` will work.
2. Then, run `conda install conda-build`.

## How to develop Streamlit

The basic developer workflow is that you run a React development server on port 3000 in one terminal and run Streamlit CLI commands in another terminal.

So that's:

### 1. One-time setup

```bash
$ make all-devel
```

Alternatively, if you're not planning on running all our tests locally, you can avoid installing a million test-only dependencies by calling this instead:

```bash
$ make mini-devel   # Alternative to "all-devel"
```

What `all-devel` does behind the scenes:

1. `make init` to install Streamlit's Python and Javascript dependencies,
   and compile our Protobufs.
   - If you used `mini-devel`, then you'll install fewer Python dependencies. That's the only difference!
2. `make install` to build and install Streamlit into your Python environment.
3. `make develop` to make it so you can edit the Python source files inside
   `lib/streamlit/` and not have to reinstall the Python package with `make install` every time.

(There's also a `make all`, which does a `make all-devel` plus a `make build` — which builds our static assets for when we want to ship the library to users. But this takes a long time and can be avoided for most development.)

### 2. Start the dev server

From a new terminal, run:

```bash
$ cd frontend
$ yarn start
```

Note that this server listens on port `3000` rather than `8501` (i.e. Streamlit's
production port). Normally you don't have to worry about this, but it may
matter when you're developing certain features.

### 3. Make sure your OS protoc version and Python's protobuf are the same version

Open another terminal, start your Python environment and
make sure protoc version and Python's protobuf are the same version.

If you're using `pipenv`, that's:

```bash
$ cd lib
$ pipenv shell

# Print out your System's Protoc version
$ protoc --version

# Print out your Python's environment Protobuf version, for example: 3.19.4
$ pip show protobuf
```

If the versions match, you're good to go, otherwise one need to install `protoc` in the same version as Python's environment `protobuf`.

#### MacOS

```bash
# Uninstall incompatible protobuf version
$ brew uninstall --ignore-dependencies protobuf
```

- Go to [Protobuf releases](https://github.com/protocolbuffers/protobuf/releases)
- Choose the [Protobuf tag](https://github.com/protocolbuffers/protobuf/tags) which matches Python's environment Protobuf version, for example [3.19.4](https://github.com/protocolbuffers/protobuf/releases/tag/v3.19.4)
- Download zip containing protoc for your system, example: [protoc-3.19.4-osx-x86_64.zip](https://github.com/protocolbuffers/protobuf/releases/download/v3.19.4/protoc-3.19.4-osx-x86_64.zip)
- Install protoc in your path, in MacOS that's:

```bash
$ curl -OL https://github.com/protocolbuffers/protobuf/releases/download/v3.19.4/protoc-3.19.4-osx-x86_64.zip
$ sudo unzip -o protoc-3.19.4-osx-x86_64.zip -d /usr/local bin/protoc
$ sudo unzip -o protoc-3.19.4-osx-x86_64.zip -d /usr/local 'include/*'
# Print out your System's Protoc version
$ protoc --version
```

- At last confirm that System's Protoc version and Python's environment Protobuf version are the same

```bash
$ cd lib
$ pipenv shell

# Print out your System's Protoc version
$ protoc --version

# Print out your Python's environment Protobuf version, for example: 3.19.4
$ pip show protobuf
```

### 4. Run Streamlit

Open another terminal, start your Python environment and run Streamlit.

If you're using `pipenv`, that's:

```bash
$ cd lib
$ pipenv shell
$ cd ..

# Now run any Streamlit command you want, such as:
$ streamlit hello

# If you want to run Stramlit without, csrf protection for development purposes:
$ streamlit hello --server.enableXsrfProtection=false
```

### 5. What to do when you modify some code

#### When you modify JS, or CSS code...

Since we use that awesome dev server above, when you change any JS/CSS code everything should automatically _just work_ without the need to restart any of the servers.

#### When you modify Python code...

When you modify Python code, you should kill the old Streamlit server, if any (<key>ctrl-c</key> on the terminal) and then restart it.

#### When you update protobufs...

If you ever modify our protobufs, you'll need to run the command below to compile
the protos into libraries that can be used in Python and JS:

```bash
$ make protobuf
```

#### When Javascript or Python dependencies change...

```bash
make init
```

### 6. Running tests

You should always write unit tests and end-to-end tests! This true for new features, but also for bugs; this way when you fix a bug you can be sure it will not show up again. So bug-fixing is actually a great way to increase our test coverage where it actually matters.

#### Python unit tests

- Run all with:

  ```bash
  $ make pytest
  ```

- Run a specific test file with:

  ```bash
  $ PYTHONPATH=lib pytest lib/tests/streamlit/the_test_name.py
  ```

- Run a specific test inside a test file with:
  ```bash
  $ PYTHONPATH=lib pytest lib/tests/streamlit/the_test_name.py -k test_that_something_works
  ```

- Some tests require you to [set up credentials](https://github.com/streamlit/streamlit/blob/main/.credentials/README.md) to connect to Snowflake and install [the `snowflake-snowpark-python` package](https://pypi.org/project/snowflake-snowpark-python/), which is only compatible with Python 3.8. They are skipped by default when running tests. To enable them and disable all others, pass the `--require-snowflake` flag to `pytest`. 

  ```bash
  $ PYTHONPATH=lib pytest --require-snowflake
  ```

#### JS unit tests

- Run all with:

  ```bash
  $ make jstest
  ```

- Run specific tests:
  ```bash
  $ cd frontend
  $ yarn test src/path/to/test_file.test.ts
  ```

NOTE: Making changes to a react component may cause unit snapshot tests (which are designed to catch unintended changes to jsx/tsx components) to fail. Once you've double-checked that all of the changes in the failing snapshot test are expected, you can follow the prompts that appear after running `make jstest` to update the snapshots, check them into source control, and include them in your PR.

#### End-to-end tests

End-to-end tests are tricky to work with due to how sensitive they are to small environment changes. Because of this,
we have instructions for test environment setup and running e2e tests in a separate [Running e2e tests and updating snapshots](https://github.com/streamlit/streamlit/wiki/Running-e2e-tests-and-updating-snapshots) document.

#### CircleCI

If you modified the Pipenv file in your PR, you also need to update the PipEnv files so the changes take effect in CircleCI too. Steps:

1. Create an environment with Python 3.7.4
2. Run `make pipenv-install`
3. Make sure a file called `lib/Pipfile.locks/python-3.7.4` got updated
4. Repeat 1-3 for other versions tested in CircleCI (You can find them at `.circleci/config.yml`)

## Troubleshooting

- On Mac OS Mojave, pyenv fails to install python versions with "zlib not available"

  ```bash
  $ xcode-select --install
  $ sudo installer -pkg /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg -target /
  ```

  - (See https://github.com/pyenv/pyenv/issues/1219 for more info)

- Unable to run unittests (pytest not installed)

  Ensure the Pipfile's dev packages are installed

  ```bash
  $ cd lib
  $ pipenv install --dev
  ```

- UserWarning: Failed to load image Python extension ...torchvision/image.so. Expected in ...site-packages/torch/lib/libtorch_cpu.dylib

  Ensure missing libraries (in this case libtorch_cpu.dylib) are present in expected location of your Python environment.

  MacOS:

  ```bash
  $ brew install libtorch

  # Replace path of this command to match your's system environment
  $ cp /usr/local/lib/libtorch_cpu.dylib /Users/<username>/.local/share/virtualenvs/<pipenv>/lib/python3.8/site-packages/torch/lib/
  ```

- Test test_streamlit_version fails, for example:

```python
def test_streamlit_version(self):
        """Test streamlit.__version__."""
        self.assertEqual(__version__, get_version())
        AssertionError: '1.11.0' != '1.11.1'
        - 1.11.0
        ?      ^
        + 1.11.1
        ?      ^
```
To fix this make sure you have setup your Python's pipenv environments correctly, upgrade your dependencies or recreate your environment and repeat setup. 

You might have double environments which mismatch for example by accident you could have created pipenv Python environment inside `streamlit` repository and second one inside `streamlit/lib`. Remove them

```bash
# cd into streamlit repository main catalogue
$ cd streamlit

# You might need to update your branch, for example: develop
$ git pull origin develop

# remove pipenv Python's environment in streamlit repository main catalogue
$ pipenv --rm  

$ cd lib

# remove pipenv Python's environment in streamlit lib directory
$ pipenv --rm  

# repeat steps related to pipenv Python's environment from the start of Contributing tutorial
$ pipenv --python 3.8
$ pipenv shell
$ pipenv install --dev

# cd into streamlit repository main catalogue
$ cd ..

$ make all-devel

# Now you should be good to go again, check it out with:
$ make pytest
```

## Introducing dependencies

We aim to only introduce dependencies in this project that have reasonable restrictions and comply with various laws. Code licensed outside of BSD and MIT must be approved by @jroes (who will subsequently get legal guidance).

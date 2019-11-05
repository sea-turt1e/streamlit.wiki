# How do I set up Streamlit in a virtual environment?

## Installing Streamlit in a virtual environment on Ubuntu

### Install Pipenv

Streamlit's officially-supported environment manager in Ubuntu is Pipenv. This is how you install it:

1. Install `pip`.

   If you use Python 3, that's:
   ```sh
   sudo apt-get install python3-pip
   ```

2. Install `pyenv`.

   The easiest way is with the [pyenv-installer](https://github.com/pyenv/pyenv-installer) script:
   ```sh
   curl https://pyenv.run | bash
   ```

3. Install `pipenv`.

   ```sh
   pip3 install pipenv
   ```

### Create a new environment with Streamlit

1. Go to the folder where your project will live:

   ```sh
   cd myproject
   ```

2. Create a new Pipenv environment in that folder:

   ```sh
   pipenv --python 3.8.0
   ```

   Where 3.8.0 is whatever version of Python you want to use.

   When you run the command above, a file called `Pipfile` will appear in `myprojects/`. This file is where your Pipenv environment and its dependencies are declared.

3. Install Streamlit in your environment:

   ```sh
   pip install streamlit
   ```

   Or if you want to create an easily-reproducible environment, replace `pip` with `pipenv` every time you instal something:
   ```sh
   pipenv install streamlit
   ```

### Use your new environment

1. Anytime you want to use the new environment, you first need to go to your project folder (where the `Pipenv` file lives) and run:

   ```sh
   pipenv shell
   ```

2. Now you can use Python and Streamlit as usual:

   ```sh
   streamlit run myfile.py
   ```
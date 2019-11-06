# How do I set up Streamlit in a virtual environment?

## Windows

Streamlit's officially-supported environment manager on Windows is [Anaconda Navigator](https://docs.anaconda.com/anaconda/navigator/).

### Install Anaconda

Follow the steps at the [Anaconda installation page](https://docs.anaconda.com/anaconda/install/windows/).

### Create a new environment with Streamlit

1. Follow the steps in [this section](https://docs.anaconda.com/anaconda/navigator/getting-started/#managing-environments) of the Anaconda "Getting Started" page

2. Click the "▶" icon next to your new environment and then "Open terminal":

   !["Open terminal" in Anaconda Navigator](https://i.stack.imgur.com/EiiFc.png)

3. In the terminal that appears, type:

   ```sh
   pip install streamlit
   ```

4. Test that the installation worked:

   ```sh
   streamlit hello
   ```

   Streamlit's Hello app should appear in a new tab in your web browser!

### Use your new environment

1. In Anaconda Navigator, open a terminal in your environment (see step 2 above).
2. In the terminal that appears, use Streamlit as usual:

   ```sh
   streamlit run myfile.py
   ```

## Mac / Linux

Streamlit's officially-supported environment manager on Mac and Linux is Pipenv. See instructions on how to install and use it below.

### Install Pipenv

1. Install `pip`.

   On a Mac, that's:

   ```sh
   sudo easy_install pip
   ```

   If you use Ubuntu and Python 3, that's:
   ```sh
   sudo apt-get install python3-pip
   ```

   (Or `python-pip` if you're still on Python 2)

   For other Linux distributions, see [this guide](https://www.makeuseof.com/tag/install-pip-for-python/).

2. Install `pipenv`.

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
   pipenv
   ```

   When you run the command above, a file called `Pipfile` will appear in `myprojects/`. This file is where your Pipenv environment and its dependencies are declared.

3. Install Streamlit in your environment:

   ```sh
   pip install streamlit
   ```

   Or if you want to create an easily-reproducible environment, replace `pip` with `pipenv` every time you instal something:
   ```sh
   pipenv install streamlit
   ```

4. Test that the installation worked:

   ```sh
   streamlit hello
   ```

   Streamlit's Hello app should appear in a new tab in your web browser!

### Use your new environment

1. Any time you want to use the new environment, you first need to go to your project folder (where the `Pipenv` file lives) and run:

   ```sh
   pipenv shell
   ```

2. Now you can use Python and Streamlit as usual:

   ```sh
   streamlit run myfile.py
   ```
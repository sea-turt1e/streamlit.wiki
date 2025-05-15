We recommend using `uv` to manage your environment and packages. It can be installed on Mac, Linux, and Windows as described [here](https://docs.astral.sh/uv/getting-started/installation/). After installation, it only takes a couple of simple steps to get started:

1. Go to the folder where your project will live:

   ```bash
   cd myproject
   ```

2. Create a virtual environment:

   ```bash
   uv venv --python 3.12
   ```

3. Install Streamlit:

   ```bash
   uv pip install streamlit
   ```

4. Activate the environment:

   On Mac/Linux:
   ```bash
   source .venv/bin/activate
   ```
   
   On Windows:
   ```powershell
   .venv\Scripts\activate
   ```

5. Test that the installation worked:

   ```bash
   streamlit hello
   ```

   Streamlit's Hello app should appear in a new tab in your web browser!

6. Now you can use Python and Streamlit as usual to run your apps:

   ```bash
   streamlit run myfile.py
   ```


For more information on how to get started with Streamlit, see the [Streamlit Quickstart Guide](https://docs.streamlit.io/library/get-started).

![Views](https://api.views-badge.org/badge/st-wiki-virtualenv)
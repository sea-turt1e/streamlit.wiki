If you're thinking about making a contribution to Streamlit, here are a handful of pointers!

- Best place to understand the command-line interface: [cli.py](https://github.com/streamlit/streamlit/blob/develop/lib/streamlit/web/cli.py)
- Best place to start to understand the general lifecycle: [bootstrap.py](https://github.com/streamlit/streamlit/blob/develop/lib/streamlit/web/bootstrap.py) (navigate this file's `run()` function to understand the basic structure of Streamlit)
- Streamlit is essentially divided into four "areas":
    - The CLI that spins up a server (in Python). Take a look at:
        - command-line interface: [cli.py](https://github.com/streamlit/streamlit/blob/develop/lib/streamlit/web/cli.py)
        - general lifecycle: [bootstrap.py](https://github.com/streamlit/streamlit/blob/develop/lib/streamlit/web/bootstrap.py) (navigate this file's `run()` function to understand the basic structure of Streamlit)
    - The Streamlit API. Users import Streamlit in their code and use these features
        - [\_\_init\_\_.py](https://github.com/streamlit/streamlit/blob/develop/lib/streamlit/__init__.py)
        - [delta_generator.py](https://github.com/streamlit/streamlit/blob/develop/lib/streamlit/delta_generator.py)
            - We did a change moving code away from that. Be sure to check out the [elements folder](https://github.com/streamlit/streamlit/tree/develop/lib/streamlit/elements) for specific UI element implementations.
    - The front end. We use React and TypeScript here!
        - It all begins in [App.tsx](https://github.com/streamlit/streamlit/blob/develop/frontend/src/App.tsx)
        - The [components folder](https://github.com/streamlit/streamlit/tree/develop/frontend/src/components) contains all of the UX elements for the frontend. Feel free to take a look and see how they connect to the Streamlit API.
    - Streamlit uses Protocol Buffers to communicate between the server and the web frontend (this is a serialization format). See the [proto folder](https://github.com/streamlit/streamlit/tree/develop/proto/streamlit/proto) for more.
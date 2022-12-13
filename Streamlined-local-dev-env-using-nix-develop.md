1. [Install Nix](https://nix.dev/tutorials/install-nix) and [enable flakes](https://nixos.wiki/wiki/Flakes)

2. Clone

```
$ git clone https://github.com/streamlit/streamlit
$ git checkout develop
$ git submodule update --init
$ cd streamlit
```

3. Open up the nix develop and build the source

```
$ nix develop
$ cd lib
$ pipenv --python 3.9
$ pipenv shell
$ cd ..
$ make all-devel
```

4. Start the hello world app

```
# Terminal 1
$ cd frontend && yarn start

# Terminal 2
$ cd lib && pipenv shell
$ cd .. && streamlit hello
```

## Testing

```
$ cd lib && pipenv install --dev && cd ..
$ pytest
$ make jstest
```

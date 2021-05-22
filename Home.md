# Web Client
The web client is hosted by Github pages! Just visit [the official site](https://twango-dev.github.io/probr/) and you should be good to go!

# Local Server Setup
Download and extract the latest release. You'll need to know where you installed this

## Install Python
Local setup is a little more complicated. We recommend that you have Python `3.8.5+` installed. Check out the [python installation guide](https://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/python.html)
> Note: We recommend you check the `Install to PATH` option

Open your terminal. Ensure that the python version is over `3.8.5`
```commandline
python --version
```
> Note: If a version is not displayed, check that you have Python added to `PATH`

## Installing Dependencies
We'll be installing the dependices next, using python's package manager.

Open your terminal, and navigate to extracted directory.
```commandline
python -m pip install -r ./api/requirements.txt
```
> Note: If you see an error message regarding versions, you many need to install a version above `3.5.8`

## Running
Open your terminal, and navigate and run `main.py`, located in the `api` directory
```commandline
cd ./api

python ./main.py
```
Great! Now the websocket is running on `ws://localhost:6969`

## View the Local Client through browser
You can visit [the offical local client](https://twango-dev.github.io/probr/index.local.html)

## View the Local Client through local files
You can launch the local client, which path is `./docs/index.local.html`

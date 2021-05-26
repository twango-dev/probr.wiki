# Features
## How does it work?
The basic model which includes statistics runs every time the text is updated. The analysis model uses [Language Tool](https://languagetool.org/) to provide users with basic grammar and formatting suggestions.
### Backend
Probr features modern backend libraries, which include
* [Language Tool](https://languagetool.org/)
* [Simple Websocket Server](https://github.com/dpallot/simple-websocket-server)
* [Textstat](https://github.com/shivam5992/textstat)
* [Sentence splitter](https://github.com/mediacloud/sentence-splitter)
### Frontend
The web page is hosted by Github pages, and is supported by multiple modern JavaScript libraries
* [Chart.js](https://www.chartjs.org/)
* [Quill](https://quilljs.com/)
### In a nutshell
This project contains the following elements
* Machine Learning
* Heuristic Algorithm

# Setup
## Web Client
The web client is hosted by Github pages! Just visit [the official site](https://twango-dev.github.io/probr/) and you should be good to go!

> Note: This is not available as I have not setup the GCE yet.

## Local Server Setup
Download and extract the latest release. 
For Windows Users, simply download `windows.zip` and run `main.exe` to run the websocket servers. You can skip the steps below.

Other OS:
Note that you'll need to know where you downloaded the release

### Install Python
Local setup is complicated. We recommend that you have Python `3.8.5+` installed. Check out the [python installation guide](https://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/python.html)
> Note: We recommend you check the `Install to PATH` option

Open your terminal. Ensure that the python version is over `3.8.5`
```commandline
python --version
```
> Note: If a version is not displayed, check that you have Python added to `PATH`

### Installing Dependencies
We'll be installing the dependices next, using python's package manager.

Open your terminal, and navigate to extracted directory.
```commandline
python -m pip install -r ./api/requirements.txt
```
> Note: If you see an error message regarding versions, you many need to install a version above `3.5.8`

### Running
Open your terminal, and navigate and run `main.py`, located in the `api` directory
```commandline
cd ./api

python ./main.py
```
Great! Now the websocket is running on `ws://localhost:6969`

### View the Local Client through browser
You can visit [the offical local client](https://twango-dev.github.io/probr/index.local.html)

### View the Local Client through local files
You can also launch the local client, which path is `./docs/index.local.html`

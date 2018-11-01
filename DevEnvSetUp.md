# Development Environment Set Up

## Installing Python 3
Python can be installed from [here](https://www.python.org/downloads/) or, on a Linux machine by using a package manager such as `yum`.

## Cloning the code base
First ensure that [git](https://git-scm.com/) is installed.

Clone the DITTO repository from https://github.com/ukaea/ditto.git to a sensible location on your local disk.

## IDE
Install [PyCharm](https://www.jetbrains.com/pycharm/): the professional edition is preferable if possible, but the free community edition is fine if not.

Within Pycharm, open the `ditto_web_api` directory (subdirectory of `ditto`) as a project. If you mistakenly open `ditto`, then simply repeat the procedure to open `ditto_web_api` instead.

In *File > Settings*
1.  select *Project:ditto_web_api > Project Interpreter* on the left-hand pane, then click the cog symbol and _Add_ in the top-right. Select *Virtualenv Environment* in the left-hand pane, then *New environment* in the main pane. *Location* should end with `\ditto\ditto_web_api\venv`, and the *Base interpreter* should point to where you installed Python earlier. Leave the boxes _Inherit global site-packages_ and _Make available to all projects_ **unticked**.
2. select *Tools > Python Integrated Tools* in the left-hand pane. Set the *Package requirements file* to be `requirements.txt` (in the `ditto_web_api` directory). Set the *Default test runner* to be `pytest`.

Open `ditto_web_api/requirements.txt`. A warning box should appear near the top of the window informing you that a packages requirements are not satisfied, and prompting you to install them. Follow the link to install them all, and wait until they have installed (progress bar is near the bottom of the window).

## Configuration file
In order to execute the app, a `configuration.ini` file is required in `ditto_web_api/DittoWebApi/`. An example template (`example_configuration.ini`) is supplied which can be copied and edited to contain appropriate values. Once updated, remember to save the file as `configuration.ini`. Set `S3Secure` to `False` for development.

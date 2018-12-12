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

To run the web API on the development VM (see above), use the following settings (but set `LoggingLevel` accordingly):
```
[Settings]
LogFolderLocation = /home/vagrant/ditto_web_api/logging
LoggingLevel = INFO
ApplicationPort = 8888
AdminGroups = dittoadmin,facilityadministrators
S3Host = 172.28.129.160
S3Port = 9000
S3AccessKey = AKIAIOSFODNN7EXAMPLE
S3SecretKey = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
S3Secure = False
RootDirectory = /home/vagrant/ditto_web_api/data
BucketStandardisation = ditto
ArchiveFileName = .ditto_archived
```

## Setting up a development VM

### Locally

The development machine runs inside a vagrant virtual machine. For this you will need to install the following software:
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](https://www.vagrantup.com/)


To start the machine navigate to the root of the repo and run
```
vagrant up
```
> Note the first time it runs it will provision the machine using Ansible, if you need to update the configuration of the machine then you can run `vagrant provision` at a later time as well

To log into the machine you then run
```
vagrant ssh
```

The Minio server should boot up when the VM is first created, but may need restarting on subsequent boots of the VM.
Check the status of the Minio server with `systemctl status minio`: if it is down then the message returned will include `Active: failed`. To restart it, use the command `sudo systemctl start minio`.

The Minio server has a browser view at `172.28.129.160:9000`. The IP address is set in the [Vagrantfile](https://github.com/ukaea/ditto/blob/master/Vagrantfile) and the port is the Minio default.

The code is then mounted in the VM at `~/ditto_web_api` (Note that `~` is equivalent to `/home/vagrant`).

From `~/ditto_web_api`, the virtual environment must be sourced to run the API or any of the tools:
```
source venv/bin/activate
```

To stop the machine run `vagrant halt`, to destroy the machine `vagrant destroy`.

## Running the web API

### In the IDE
Open `ditto_web_api/DittoWebApi/run_ditto.py` and click on the green triangle to the left of the line
```
if __name__ == "__main__":
```

### On the development VM

Once you have logged into the VM, navigated to the synced directory, and activated the virtual environment, you can boot up the API with `PYTHONPATH=./ python DittoWebApi/run_ditto.py`:
```
(venv) [vagrant@localhost ditto_web_api]$ PYTHONPATH=./ python DittoWebApi/run_ditto.py
2018-11-01 11:52:04,719 ditto-web-api INFO     Starting DITTO Web API
```

The DITTO API is listening on `172.28.129.160:8888`. The IP address is set in the [Vagrantfile](https://github.com/ukaea/ditto/blob/master/Vagrantfile) and the port in the [DittoWebApi run file](https://github.com/ukaea/ditto/blob/master/ditto_web_api/DittoWebApi/run_ditto.py).

## Checking code quality

### On the development VM

Once you have logged into the VM, navigated to the synced directory, and activated the virtual environment, you can run the code analysis with `sh runCodeAnalysis.sh` and the code coverage with `sh runCodeCoverage.sh`.

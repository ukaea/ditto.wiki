# DITTO Architecture

## Context

![DITTO context](images/Architecture-Context.png)

The primary aim of the Data for IRIS Transport TOol (DITTO) is to facilitate replication of experiment data from research site to another.

## Containers

Each research team using DITTO will have its own deployment of the tool. This simplifies the **Data security** aspects (see below) of the system.

![DITTO Containers](images/Architecture-Containers.png)

DITTO will consist of several main components to separate the concerns:

### Web API routing (handlers)

The thin layer around the web API will be responsible for providing routes and directing requests to the appropriate services inside the web API.

### Security service



### Internal data service
The internal data service accesses (read-only) the permitted directories of local file system.

### External data service
The external data service wraps the Boto SDK, passing in the required credentials and handling errors.

### Data replication service
The Data replication service co-ordinates the activities of the Internal and External data services, in line with the precise requirements of the operation (whether or not to update modified files, etc).

### Logging and monitoring service
The logging and monitoring service will be responsible for proving a generic logging mechanism to the rest of the web API as well as a way to gather metrics about the system.

## Components



## Technologies

The technology stack selection has been based on the principles of:

*   Making use of **Open Source Software**
*   Using technology SCD already supports
*   Selecting modern, well supported frameworks to ensure long term sustainability (within the bounds of the previous principle)

DITTO is a Python web API using the Tornado framework that connects to the S3 interface using Boto.

### Languages
* [Python 3](https://www.python.org/) - Python 3.6 or later is required

### Frameworks
* [Tornado](https://www.tornadoweb.org/en/stable/) - web API framework in Python
* [Boto](http://boto.cloudhackers.com/en/latest/) - S3 client framework in Python

### Tools
* [Git](https://git-scm.com/), [GitHub](https://github.com/) - version control and project management
* [PyTest](https://docs.pytest.org/en/latest/) - unit testing framework for Python and Tornado
* [flake8](http://flake8.pycqa.org/), [pylint](https://www.pylint.org/) - automated code quality review
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads), [Vagrant](https://www.vagrantup.com/) - automated deployment of Virtual Machine (VM) for development and system testing
* [Ansible](https://www.ansible.com/) - automated provisioning of Vagrant VM
* [Minio server](https://www.minio.io/) - local S3 interface for system testing

## Quality

### Coding Standards
DITTO uses Flake8 and PyLint for static code analysis and PyTest for unit tests.

### Security
All code must have the ability to be made open-source, and so no credentials should be stored in the code base.

### Data security
Access control to data must be maintained on the replicated data. As such, it may be necessary for the team administering the S3 interface to set up a separate account for each research group at Culham. Consequently, there would be a separate deployment of DITTO for each account: each research group would then access their deployment with a secure token.

### Testing

Due to the nature of the system requiring external components (e.g. S3 interface) some of the integration and system testing will have to be run manually, but they will still be based on scripts.

As much effort as possible should be made to automate unit, integration and system testing. The DITTO code base includes a system test set up in Python to automatically provision a local system and run system tests against it. The system tests use a given/when/then structure to allow non-developers to write the system tests (whereby the steps are filled in by a developer).

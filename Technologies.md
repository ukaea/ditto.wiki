# Technologies

The technology stack selection has been based on the principles of:

*   Making use of **Open Source Software**
*   Using technology SCD already supports
*   Selecting modern, well supported frameworks to ensure long term sustainability (within the bounds of the previous principle)

DITTO is a Python web API using the Tornado framework that connects to the S3 interface using Boto.

## Languages
* [Python 3](https://www.python.org/) - Python 3.6 or later is required

## Frameworks
* [Tornado](https://www.tornadoweb.org/en/stable/) - web API framework in Python
* [Boto](http://boto.cloudhackers.com/en/latest/) - S3 client framework in Python

## Tools
* [Git](https://git-scm.com/), [GitHub](https://github.com/) - version control and project management
* [PyTest](https://docs.pytest.org/en/latest/) - unit testing framework for Python and Tornado
* [flake8](http://flake8.pycqa.org/), [pylint](https://www.pylint.org/) - automated code quality review
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads), [Vagrant](https://www.vagrantup.com/) - automated deployment of Virtual Machine (VM) for development and system testing
* [Ansible](https://www.ansible.com/) - automated provisioning of Vagrant VM
* [Minio server](https://www.minio.io/) - local S3 interface for system testing

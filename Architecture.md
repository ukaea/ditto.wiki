# DITTO Architecture

## Context

![DITTO context](images/Architecture-Context.png)

The primary aim of the Data for IRIS Transport TOol (DITTO) is to facilitate replication of experiment data from research site to another.

## Containers

Each research team using DITTO will have its own deployment of the tool. This simplifies the [Data Security](Data-Security) aspects of the system.

![DITTO Containers](images/Architecture-Containers.png)

DITTO will consist of several main components to separate the concerns:

### Web API routing (handlers)

The thin layer around the web API will be responsible for providing routes and directing requests to the appropriate services inside the web API.

### Security service

The security service interacts with the local security system to confirm user credentials and group membership.

See [Data Security](Data-Security) for more information.

### Bucket settings service

Each bucket managed by DITTO has a local root directory associated with it, and a group or groups of users who are permitted to interact with it. The bucket settings service is responsible for keeping track of this.

See [Data Security](Data-Security) for more information.

### Internal data service
The internal data service accesses (read-only) the permitted directories of local file system. Embedded in the internal data services is an archiver that is passed information about transfers performed using ditto and converts this information into meta-data. The archiver writes this meta-data to .ditto_archived files (invisible to the rest of the internal data service) that are updated with each transfer.

### External data service
The external data service wraps the Boto SDK, passing in the required credentials and handling errors.

### Data replication service
The Data replication service co-ordinates the activities of the Internal and External data services, in line with the precise requirements of the operation (whether or not to update modified files, etc).

### Logging and monitoring service
The logging and monitoring service will be responsible for proving a generic logging mechanism to the rest of the web API as well as a way to gather metrics about the system.

## Components

# DITTO Architectural Decision Record

## Use of Tornado

The [Tornado](https://www.tornadoweb.org/en/stable/) framework for web APIs was chosen instead of [CherryPy](https://cherrypy.org/) (used previously for the DMS project) because Tornado is better able to handle a large number of requests than CherryPy.

## Use of the Boto SDK

The Boto SDK was chosen on the advice of the engineers responsible for maintaining and developing the ECHO storage.

An alternative SDK, [Minio](https://github.com/minio/minio-py), was considered but found to be incompatible with the ECHO S3 interface. The Minio SDK appears to always insert a region value into a create bucket request, which causes an error at the ECHO S3 end.

This does not affect the use of the Minio Server tool in system testing.

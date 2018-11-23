# DITTO Deployment

## Version number
GitHub tag

## Configuration
**Never commit your configuration file to GitHub.**

Create a `configuration.ini` file in `ditto_web_api/DittoWebApi`, using `example_configuration.ini` as a template.

### Logging

Options for the `LoggingLevel` are:

* CRITICAL
* ERROR
* WARNING
* INFO
* DEBUG

Upper-case is required.

See [here](https://docs.python.org/3/library/logging.html#logging-levels) for more information.

### Bucket naming standards

As well as applying the standard S3 naming conventions for buckets, (see [here](https://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html)) the bucket names must start with the prefix `ditto` as specified in the configuration file. This will restrict the creation of all new bucket names to the standard format of `ditto-bucketname`.

*Note prefix `ditto-` must be included in the specified name when creating a bucket. 

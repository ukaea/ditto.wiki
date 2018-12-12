# Data security

## User authorisation and group membership

`ConfigSecurityService` is a placeholder implementation of `ISecurityService`, written for development purposes only. Storing user passwords as plaintext is very risky, and used here only for simplicity.

**Under no circumstances use ConfigSecurityService in production**

An example of `ditto/ditto_web_api/DittoWebApi/security_configuration.ini` for development purposes only:

```
[Adam]
password = p@ssw0rd
groups = group1

[Bertha]
password = s3cr3t
groups = group2, admin
```

## GDPR

Note that to aid development messages are logged by `ConfigSecurityService` that include usernames. Since no real users ever use the system during development there are no GDPR-related issues. However, this is an issue that needs to be considered when developing a production-ready implementation of `ISecurityService`: logging when individuals use the system is a form of personal data. It is your responsibility to ensure that this is handled appropriately.

## Bucket settings

For each bucket on the S3 storage, there are settings associated with it:

* A root data directory on the local data storage. Only files inside this directory or its subdirectories (recursive) may be uploaded to the corresponding S3 bucket.
* An optional archive root directory. When files are transferred, a corresponding directory structure of archive files is formed from the specified root. Each directory directly containing files will be included in the new tree containing an archive file showing the transfer of its files. If this setting is missing then the data root directory is taken as a default value.
* A user group or list of user groups. Only users belonging to one of the groups for a bucket may interact with it.

An example of `ditto/ditto_web_api/DittoWebApi/bucket_settings.ini` for development purposes:

```
[ditto-example1]
groups = group1
data_root = /usr/tmp/data1

[ditto-example2]
groups = group1, group2
archive_root = /usr/tmp/archive
data_root = /usr/tmp/data2
```

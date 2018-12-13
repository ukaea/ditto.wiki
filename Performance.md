# Performance

## Upload speed: Abingdon - Harwell, 12 Dec 2018

Random files were generated in sizes of approximately 16MB, 32MB, 64MB, 128MB, 256MB, 512MB, 1GB, 2GB, 4GB. In addition, a directory of eight 64MB random files (totalling 512MB) files was also generated, to test whether uploading multiple files would perform very differently to a single file of the same total size.

These files were uploaded using the `copydir` route of the DITTO API and the upload times recorded for each. The results show that there was a fairly consistent upload speed of around 2 minutes per GB. The exception to this is for a single small file, as time establishing the connection is of relatively greater significance in this case.

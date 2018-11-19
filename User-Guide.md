# Ditto user guide

The primary aim of the Data for IRIS Transport TOol (DITTO) is to facilitate replication of experiment data from research site to another.

## Getting started

## Submitting a request
|Functionality|Handler|Request|Input|Output|
|---|---|---|---|---|
|List the files that are present in the S3 bucket with optional argument to list from within a particular directory (else lists whole bucket content) | `listpresent` | `post` | `{"bucket": "name_of_bucket_to_search", "directory": "name_of_directory_with_path_to_view_files_from"}`|`[{"object_name": "path_to_first_file/first_file_name"},...,{"object_name": "path_to_nth_file/nth_file_name"}]`|
|Copy all files available in a directory into an S3 bucket preserving the directory structure and returning an error if the directory already exists in the S3 bucket. Optional argument of directory to specify a sub-directory to copy from, else tries to copy entire root directory specified in configuration file  | `copydir` | `post` | `{"bucket": "name_of_bucket_to_copy_into", "directory": "name_of_directory_with_path_to_copy_from"}`|`{"message": "Transfer successful", "new files uploaded": number_of_new_files_uploaded, "files updated": number_of_files_updated, "files skipped": number_of_files_not_transferred, "data transferred (bytes)": total_data_transferred}`|
|Copy all new files available in a directory into an S3 bucket preserving the directory structure. Optional argument of directory to specify a sub-directory to copy from, else uses entire root directory specified in configuration file  | `copynew` | `post` | `{"bucket": "name_of_bucket_to_copy_into", "directory": "name_of_directory_with_path_to_copy_from"}`|`{"message": "Transfer successful", "new files uploaded": number_of_new_files_uploaded, "files updated": number_of_files_updated, "files skipped": number_of_files_not_transferred, "data transferred (bytes)": total_data_transferred}`|
|Copy all new  and update modified files available in a directory into an S3 bucket preserving the directory structure. Optional argument of directory to specify a sub-directory to copy from, else uses entire root directory specified in configuration file  | `copyupdate` | `post` | `{"bucket": "name_of_bucket_to_copy_into", "directory": "name_of_directory_with_path_to_copy_from"}`|`{"message": "Transfer successful", "new files uploaded": number_of_new_files_uploaded, "files updated": number_of_files_updated, "files skipped": number_of_files_not_transferred, "data transferred (bytes)": total_data_transferred}`|
|Create a new bucket in the S3 storage. Returns a warning if the bucket name is invalid and confirmation when successful. Note, bucket name must follow the naming standard mentioned in the [deployment page](https://github.com/ukaea/ditto/wiki/Deployment#bucket-naming-standards) | `createbucket` | `post` | `{"bucket": "Name of the bucket to create"}`|`{"message": "Bucket bucket_name created", "bucket": "bucket_name"}`|
|Delete a file from the S3 storage, returns an error if the file does not exist on the S3 storage. Input require the name of the file including the relative path from the root directory specified in the configuration file  | `deletefile` |`delete`|`{"bucket": "Name_of_bucket_from_which_to_delete_file", "file": "Name_of_file_to_delete_with_path"}`|`{"message": "File path_to_file/file_name, successfully deleted from bucket bucket_name", "file": "path_to_file/file_name", "bucket": "test-bucket-name"}`|



 

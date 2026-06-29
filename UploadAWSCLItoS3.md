## Uploading the collected files to the provisioned S3 bucket with AWS CLI
You'll need [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions) and install it on your machine.

### Provided access information by CPIRT
* Host name/Host (2) for example: eu-west-2.s3.amazonaws.com
* Access Key ID (4)
* Secret access key (5)
* Remote directory/Default remote Directory (6) for example /cpirt-ticket-135007-bucket-prod

Run the configuration, which allows you to set the connection details
```bash
aws configure
```
Enter the provided information
* AWS Access Key ID (4)
* AWS Secret Access Key (5)
* Default region name, derived from (2) for example _eu-west-2_
* Default output format, leave as is

Commence the upload, ensure you use the correct bucket and add the folder name of the complete folder you want to upload accordingly
```bash
aws s3 cp /[folder_name] s3://[Remote directory/Default remote Directory (6)]/Uploads/[folder_name]/ --recursive
```
An example would be _aws s3 cp /CPIRT/KAPECOLLECTION s3://cpirt-ticket-1235007-bucket-prod/Upload/KAPECOLLECTION/ --recursive_

### Troubleshooting
**I cannot connect to the bucket**
* Doublecheck the information provided by CPIRT
* Ensure you have used the derived name for the region so it does not include _s3._ nor _.amazonaws.com_
* Ensure you have used the correct bucket _Remote directory/Default remote Directory_ in your command after s3://

**I cannot download nor rename folder/files**
* This is a limitation imposed on the set of credentials provided to you. CPIRT provided you either a different key pair so you can download, or CPIRT provided you another means to download securely

**Is CPIRT automatically notified of new uploads**
* No, CPIRT is not, so please, do inform them if an upload finished
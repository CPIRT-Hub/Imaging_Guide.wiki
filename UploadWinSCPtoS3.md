## Uploading the collected files to the provisioned S3 bucket with WinSCP
You'll need [WinSCP](https://winscp.net/eng/download.php) and install it on your machine. Start WinSCP and start a new session via the login screen or clicking a new tab.

Read carefully through the settings details below. The elements have been labelled in the image below.

![uploading to S3 with WinSCP](https://raw.githubusercontent.com/CPIRT-Hub/Imaging_Guide/refs/heads/main/Resources/Images/UploadS3_WinSCP.png)


### Default settings to connect to an S3 bucket
* File Protocol/Protocol (1)

### Provided access information by CPIRT
* Host name/Host (2) for example: eu-west-2.s3.amazonaws.com
* Access Key ID (4)
* Secret access key (5)
* Remote directory/Default remote Directory (6) for example /cpirt-ticket-135007-bucket-prod

### Fill out and/or verify

* (1) Select ‘Amazon S3’ in the dropdown menu for ‘File protocol’
* (2) Adjust Host name
* (4 & 5) Fill out Access key ID/Secret access key pair
* Click Advanced
* Click Directories
* (6) Fill out Remote directory ⚠️ Note the prepending ‘/’
* Press OK and Login

### Troubleshooting
**I cannot connect to the bucket**
* Doublecheck the information provided by CPIRT
* Ensure you have the prepending '/' in the _Remote Directory/Default_ remote Directory field

**I cannot download nor rename folder/files**
* This is a limitation imposed on the set of credentials provided to you. CPIRT provided you either a different key pair so you can download, or CPIRT provided you another means to download securely

**Is CPIRT automatically notified of new uploads**
* No, CPIRT is not, so please, do inform them if an upload finished

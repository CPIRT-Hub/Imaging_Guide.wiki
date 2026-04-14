## Uploading the collected files to the provisioned S3 bucket with FileZilla Pro
You'll need [FileZilla Pro](https://filezillapro.com/filezilla-pro/) and install it on your machine. Start FileZilla Pro and start a new site via the site manager. Name the new site.

Read carefully through the settings details below. The elements have been labelled in the image below.

![uploading to S3 with FileZilla Pro](https://raw.githubusercontent.com/CPIRT-Hub/Imaging_Guide/refs/heads/main/Resources/Images/UploadS3_FZPro.png)


### Default settings to connect to an S3 bucket
* File Protocol/Protocol (1)

### Provided access information by CPIRT
* Host name/Host (2) for example: s3.eu-west-2.amazonaws.com
* Access Key ID (4)
* Secret access key (5)
* Remote directory/Default remote Directory (6) for example /cpirt-ticket-135007-bucket-prod

### Fill out and/or verify

* (1) Select ‘Amazon S3’ in the dropdown menu for ‘File protocol’
* (2) Adjust Host name
* (3) Leave Login Type as ‘Normal’
* (4 & 5) Fill out Access key ID/Secret access key pair
* Click Advanced
* Click Directories
* (6) Fill out Remote directory ⚠️ Note the prepending ‘/’
* Press OK and Login

### Troubleshooting
**Why can't I use the free FileZilla**
* The free version of FileZilla does not support the S3 protocol. You may want to consider [WinSP](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/UploadWinSCPtoS3) for a Windows client

**I cannot connect to the bucket**
* Doublecheck the information provided by CPIRT
* Ensure you have the prepending '/' in the _Remote Directory/Default_ remote Directory field

**I cannot download nor rename folder/files**
* This is a limitation imposed on the set of credentials provided to you. CPIRT provided you either a different key pair so you can download, or CPIRT provided you another means to download securely

**Is CPIRT automatically notified of new uploads**
* No, CPIRT is not, so please, do inform them if an upload finished

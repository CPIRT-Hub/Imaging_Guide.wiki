## Capturing Linux Disks
Disk acquisition on Linux should be performed as quickly and simply as possible. For CPIRT purposes, the workflow is reduced to four essential steps:
* [Check if the disk is encrypted](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/LinuxDiskIfEncrypted)
* If the disk is NOT encrypted → [acquire a raw disk image with dd](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/LinuxDiskdd)
* If the disk IS encrypted → [image only the decrypted (mounted) partition](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/LinuxDiskDecryptedPartition)
* Zip and upload
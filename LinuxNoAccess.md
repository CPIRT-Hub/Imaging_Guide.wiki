## Limited or no access to a Linux system
If no access to the Linux system is possible—because the machine will not boot, credentials are unavailable, or the host is otherwise inaccessible—the acquisition workflow is effectively the same as the workflow described in Section [5.ii. No Access](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/WindowsNoAccess)

The same core steps apply:
* Remove the disk from the target system.
* Connect it to the engineering workstation using the appropriate adapters (SATA, NVMe, SAS, etc.).
* Perform a full disk image of the device using the tools and procedures described in Section [5.ii. No Access](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/WindowsNoAccess) ([FTK Imager](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/WindowsDisk) or an equivalent Linux acquisition tool, such as [dd](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/LinuxDiskdd)).

Perform offline file-based triage if needed.
Linux disks can be imaged on either a Windows-based engineering workstation (using [FTK Imager](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/WindowsDisk)) or a Linux workstation (using [dd](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/LinuxDiskdd)). The workflow is unchanged.
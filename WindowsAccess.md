## Access to a physical Windows machine
If during incident response there is still a possibility to access a physical Windows based target machine for evidence collection that opens a good way to do a collection of memory-, full disk and triage images. The needed condition for being able to execute the techniques in this section are the following: 
1.	Access to the machine is possible, by a physical keyboard and screen or by a functioning remote desktop application. 
2.	A local- or domain-administrator credential pair that allows to run software and scripts on the target machine with elevated credentials. 
3.	External mass storage device (either an external drive or external mounted volume)  prepared with the needed software’s and scripts.
    1.	[FTK Imager](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/FTKImager) 	(Full disk and Memory Images)
    2.	[DumpIt](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/Dumpit) (Alternative software for memory images)
    3.	[Kape](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/KAPE) 		(Triage Images) 


### Relevant sections:
* [Memory](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/WindowsMemory)
* [Disk](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/WindowsDisk)
* [Triage](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/WindowsTriage)
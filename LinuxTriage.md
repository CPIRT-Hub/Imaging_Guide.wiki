## Collecting a triage from a Linux system
When access to the Linux system is available and elevated privileges can be obtained, a triage collection can be performed. For CPIRT purposes, this collection should be fast, standardized, and produce a compact set of high-value artifacts.

CPIRT recommends using [DFIR Linux Collector (LFC)](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/LinuxTriageDFIRCollector) as the primary triage tool for Linux hosts.
It is a standalone script that collects:
* System information
* Running processes
* Network connections and sockets
* User accounts and shell histories
* SSH keys and configurations
* Logs (syslog, auth logs, journal)
* Browser artifacts (Firefox/Chrome)
* File metadata & timelines
* Optional memory capture (via [AVML](https://github.com/CPIRT-Hub/Imaging_Guide/wiki/LinuxMemoryAVML))

All results are packaged into a compressed archive suitable for upload.
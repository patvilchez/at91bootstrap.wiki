# SAM-BA
SAM-BA (SAM Boot Assistant In-system Programmer) can run on:
* Windows 32-bit and 64-bit
* Linux x86 and x86_64 (Cf. Tested Linux distributions)

Pointing hand Source code for SAM-BA 3 is available on GitHub: SAM-BA - SAM Boot Assistant git repository.

SAM-BA is able to program flash media through the following communication links:
* debug port (DBGU) whether they connect through RS232 or USB-serial links
* USB device (aka USB gadget)
* SAM-BA on Linux uses the USB connection through CDC to communicate with the device
* on Windows systems, JTAG SAM-ICE or J-Link
![CCIDB_Banner](https://user-images.githubusercontent.com/68403205/194215029-76fde9a1-960e-4753-bd92-cd5fd11125a5.png)
# Installing CCIDB

## Windows 7/8/8.1/10/11
---
Installation of CCIDB can take some time, but the process boils down to:

1. Download WAPP.
2. Install WAPP.
3. Download CCIDB's source code.
4. Install CCIDB on WAPP.

A more detailed guide is available on [this wiki page](https://github.com/wagwan-piffting-blud/ccidb/wiki/Windows-Installation).

## Mac
---
Same as above, just with the Mac installer instead of the Windows one.

## Linux
---
Depending on your distro, you may have a number of options for installation. Substitute `apt` with your distro's package manager if need be, and install all of the following:

1. Apache: `sudo apt install apache2`
2. PHP (anything above version 7+, 8 is preferred): `sudo apt install php8.1`
3. PostgreSQL (version 14.5 preferred): `sudo apt install postgresql-14`

After installing all of the above, drop the CCIDB source into the local web directory for your distro and you're off to the races!
# / 
root directory
# /bin 
command binaries 
# /boot 
Boot loader files 
# /dev 
device files 
# /etc 
"anything configurable"
# /etc/opt 
Configuration files for add-on packages  
# /etc/sgml 
catalogs Configuration files
# /etc/X11 
X Window System Configuration files  
# /etc/xml 
XML Configuration files 
# /home 
User home directory 
# /lib 
Libraries for the binaries linked to /bin and /sbin.  
# /media 
Mount points for removable media 
# /mnt 
Temporarily mounted filesystems. 
# /opt 
Optional application software packages.
# /proc 
Virtual filesystem providing process and kernel information as files.
# /root 
Home directory for the root user. 
# /run 
Run-time variable data: Information about the running system since last boot
# /sbin 
Essential system binaries, e.g., fsck, init, route. 
# /srv 
Site-specific data served by this system, such as data and scripts for web servers, data offered by FTP servers, and repositories for version control systems (appeared in FHS-2.3 in 2004). 
# /sys 
Contains information about devices, drivers, and some kernel features.[7] 
# /tmp 
Temporary files (see also /var/tmp). Often not preserved between system reboots, and may be severely size restricted. 
# /usr 
Secondary hierarchy for read-only user data; contains the majority of (multi-)user utilities and applications.[8] 
# /usr/bin 
Non-essential command binaries (not needed in single user mode); for all users. 
# /usr/include 
Standard include files. 
# /usr/lib 
Libraries for the binaries in /usr/bin and /usr/sbin. 
# /usr/lib<qual> 
Alternative format libraries, e.g. /usr/lib32 for 32-bit libraries on a 64-bit machine (optional). 
# /usr/local 
Tertiary hierarchy for local data, specific to this host. Typically has further subdirectories, e.g., bin, lib, share.[9] 
# /usr/sbin 
Non-essential system binaries, e.g., daemons for various network-services. 
# /usr/share 
Architecture-independent (shared) data. 
# /usr/src 
Source code, e.g., the kernel source code with its header files. 
# /usr/X11R6 
X Window System, Version 11, Release 6 (up to FHS-2.3, optional). 
# /var 
Variable files—files whose content is expected to continually change during normal operation of the system—such as logs, spool files, and temporary e-mail files. 
# /var/cache
 Application cache data. Such data are locally generated as a result of time-consuming I/O or calculation. The application must be able to regenerate or restore the data. The cached files can be deleted without loss of data. 
# /var/lib
 State information. Persistent data modified by programs as they run, e.g., databases, packaging system metadata, etc. 
# /var/lock
 Lock files. Files keeping track of resources currently in use. 
# /var/log
 Log files. Various logs. 
# /var/mail
 Mailbox files. In some distributions, these files may be located in the deprecated /var/spool/mail. 
# /var/opt
 Variable data from add-on packages that are stored in /opt. 
# /var/run
 Run-time variable data. This directory contains system information data describing the system since it was booted.[10]

In FHS 3.0, /var/run is replaced by /run; a system should either continue to provide a /var/run directory, or provide a symbolic link from /var/run to /run, for backwards compatibility.[11]

# /var/spool
 Spool for tasks waiting to be processed, e.g., print queues and outgoing mail queue. 
# /var/spool/mail
 Deprecated location for users' mailboxes.[12] 
# /var/tmp
 Temporary files to be preserved between reboots. 

# RHEL 7 Identical content directories

### {/bin and /usr/bin} 
### {/sbin and /usr/sbin} 
### {/lib and /usr/lib} 
### {/lib64 and /usr/lib64}

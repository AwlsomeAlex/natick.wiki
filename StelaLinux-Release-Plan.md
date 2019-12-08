StelaLinux at the moment is an experiment of creating my own custom Linux distribution. However, there are a few directions I could go with it. For example, with many distributions running from i386 support, StelaLinux could fill the void and give old machines new meaning. Or it can turn into a general use distribution like Ubuntu. Along with releases, that is a gray area right now but will be defined below with the different phases of StelaLinux. 

# StelaLinux Nebulozo
This will be the beginning part of StelaLinux. This is the transition period between a bootable system and a "complete" system. Bootable means something works, but it is not very usable. "Complete" means there is a practical use case for it. Implemented features will be core Linux distribution features like system libraries, basic Unix utilities, SSH, etc. Along with this, StelaLinux will gain the feature of being installable in this release. 

### Notes:
* There is no release model, and packages will be updated as they come out. Releases will be distributed in the form of Technical Previews to show off features. 

# StelaLinux Bruna Nano
This will be the beginning of package management for StelaLinux, which will turn it into a completely usable system. Package management will handle every package **except musl**, as that requires a whole different update pattern. At this point, all basic Linux libraries and packages will exist, and StelaLinux will be "relatively" usable. It will also include Disk Management utilities and feature the GRUB Bootloader instead of Syslinux.

### Notes:
* There will be no release model until a package manager is developed. Once this happens, StelaLinux will turn into a rolling release system, with new ISOs being produced when needed.
* Until rolling release, releases will be in the form of Technical Previews.

# StelaLinux Ceres
TBA

# StelaLinux Alfa Centaŭroj
TBA

# StelaLinux Supernovaoj
TBA

# StelaLinux Neŭtrono
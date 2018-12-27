Welcome to the RPI2JAMMA_JUST4FUN wiki!

The story begin...

# First Contact 

RPI2JAMMA seems to be an hardware component which is able to be plugged into an Arcade Cabinet. This HW Component converts a Raspberry PI to a JAMMA compliant card. 

I have bought the card to a friend of mine in France. Thanks to him :) (@Skeletor)

To operate wit RPI2JAMMA, you need : 

- A Raspberry PI
- A SDCard with a specific kind of image (more details just beyond)
- An arcade cabinet (^^)

# Case of the Operating system

Operating system is a kind of Debian packaged with some specifics configuration and options. Perhaps I will take a look on the hardware himself but, for the moment, i will study the operating system and the story begin with a RAR file containing a Linux image.

# RAR File, where are u ?

First thing a little bit curious, i don't have found any website where is possible to download the RAR file containing Linux image. My HW comes with the "B11" version of the custom debian OS. But, after some searches, i found that the last available version was the B13 (as i write, December 27th 2018).

Fortunately, Zkeletor has helped me to get the last version ! Here we go .

# RPI2XXXXX_aje_fr_B13.rar

This .rar contains a dot img. To operate with the RPI2JAMMA, you need to write this image to the SDCARD. But in my case, i prefer to open the beast to see how deep the rabbit hole goes (yes i'm a poetry).

# Follow me, we are going inside

* 1/ Unrar the rar

* 2/ we get the .img . Take a look at the disk structure > fdisk -lu RPI2XXXXX_aje_fr_B13.img

Disk RPI2XXXXX_aje_fr_B13.img: 3.7 GiB, 3965190144 bytes, 7744512 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xa8fe70f4

Device                    Boot Start     End Sectors  Size Id Type
RPI2XXXXX_aje_fr_B13.img1       8192   93802   85611 41.8M  c W95 FAT32 (LBA)
RPI2XXXXX_aje_fr_B13.img2      98304 7744511 7646208  3.7G 83 Linux

There is two partitions inside. 

* 3/ What kind of filesystems ? > parted -m RPI2XXXXX_aje_fr_B13.img print

RPI2XXXXX_aje_fr_B13.img:3965MB:file:512:512:msdos::;
1:4194kB:48.0MB:43.8MB:fat32::lba;
2:50.3MB:3965MB:3915MB:ext4::;

The linux file system is an EXT4 one. The other one is a FAT32. 

* 4/ Ok, so mount it to see contents > partx -v -a RPI2XXXXX_aje_fr_B13.img (you must be root for this part :) )

and i mount both drives : 

/dev/loop0p1 on /media/heaven4all/RPI2XXXXX type vfat (ro,nosuid,nodev,relatime,uid=1000,gid=1000,fmask=0022,dmask=0022,codepage=437,iocharset=ascii,shortname=mixed,showexec,utf8,flush,errors=remount-ro,uhelper=udisks2)
/dev/loop0p2 on /media/heaven4all/rootfs type ext4 (rw,nosuid,nodev,relatime,data=ordered,uhelper=udisks2)
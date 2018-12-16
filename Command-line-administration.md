
Certain administration actions, some of them  very important, like the change of the password, can take place only through a terminal using the command-line. 

For this you either need a display and keyboard attached to your Raspberry Pi or when connected to it through WiFi, to use a terminal (in Linux and MacOS the terminal application is called "**Terminal**" while in Windows you can use [Putty](https://mediatemple.net/community/products/dv/204404604/using-ssh-in-putty-) or [OpenSSH for Windows 10](https://www.simplehelp.net/2016/03/13/how-to-ssh-from-windows-10/)) where you should run the following command:

`ssh pi@10.0.0.1 `

The default password of the default user "pi" is "mazizone" but you should make sure to change it, as described below.

Before any of the commands above make sure to login as "root" with the following command:

`sudo su`

**Changing root password**

`passwd`

**Extending the memory space**

`sudo raspi-config`

**Resetting the default URL**

`cd /root/back-end`

`sh mazi-domain.sh -d portal.mazizone.eu`


**Resetting the mazi_admin password**

`cd /root/back-end`

`sh mazi-resetpswd.sh`

**Update to newest version**

(needs access to the Internet)

`cd /root/back-end`

`git pull`

`cd /root/portal`

`git pull`

**Copying a file to a specific folder**

From a terminal on your computer type:

`scp <filename> pi@10.0.0.1:/home/pi`

From the terminal connected to the Raspberry Pi:

`cp /home/pi/<filename> <destination-folder>`

Note: From your computer, you can only copy files to the "/home/pi" directory. Afterwards you can ssh to the Raspberry Pi and become the root user to copy the file to the right system directory.



**Making a copy of the Raspberry Pi image**

If you have done changes in your MAZI Zone and want to create an image out of it, take out the SD card from your Raspberry Pi, connect it with your computer, and follow the following instructions:

(In this example the SD card is located at /dev/mmcblk0 and linux (Debian Stretch) is used)

1. Find the memory addresses of the partitions on the SD card:
As root (or sudo) run:

<pre>
fdisk -l /dev/mmcblk0   (where "-l" stays for "list"). This will give somethink like:
</pre>

<pre>
Disk /dev/mmcblk0: 14.9 GiB, 15931539456 bytes, 31116288 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xb40738ab

Device         Boot  Start      End  Sectors  Size Id Type
/dev/mmcblk0p1        8192   137215   129024   63M  c W95 FAT32 (LBA)
/dev/mmcblk0p2      137216 15564799 15427584  7.4G 83 Linux
</pre>

Important things to notice are the sector size which here is 512 byte, and the end sector of the last image, here is 15564799.

2. copy the SD to the disk by typing:

<pre>    
dd if=/dev/mmcblk0 of=my_output_file.img bs=512 count=15564799
</pre>

This command reads "data duplicate (dd) input file (if) to output file (of) with block size (bs) of 512 byte and copy a number of blocks equal to "count"



**Changing the max. number of clients and the timeout**

By default, 190 users can be enabled to connect to the MAZIzone: DHCP issues this many leases. These leases are issued for 12 hours. In a busy deployment (e.g. at a festival) where people are logging in for a rapid, small interaction such as filling in an entry to the guestbook, you may find you run out of leases and further users are refused access until some of the leases expire.

There are two ways to overcome this problem

    Extend number of leases so more people can connect: you can extend the number to 240
    Reduce the time period of the leases so some are released and can be reused (e.g. to 2 hours)

To make these changes, you need to SSH into the command line of the MAZIzone using a program like putty. Default settings: login in to 10.0.0.1, username pi, password mazizone

Change directory to the configuration file directory cd /etc/

Open the configuration file (dnsmasq.conf) and make the changes sudo nano dnsmasq.conf

Line 15 notes: dhcp-range=10.0.0.10,10.0.0.200,255.255.255.0,12h

(1) To change number of leases: currently these are from 10.0.0.10 to 10.0.0.200. You can change .200 to .250 to make 250-10 = 240 leases. Change this number, and save the file (Ctrl O to write the change, Ctrl X to exit the file).

(2) To change the lease time length, in Line 15, change "12h" (12 hours) to the number of hours you wish the leases to be held for. If you think people will only engage with the MAZIzone for a short period of time, you could change this to "2h" for example. Change this number, and save the file (Ctrl O to write the change, Ctrl X to exit the file).

To change the max. number of clients that can connect in a certain duration you can change the file:
`/etc/dnsmasq.conf`


After saving the file you should do: 

`service dnsmasq restart`


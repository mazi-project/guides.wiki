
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

**Changing the max. number of clients and the timeout**

To change the max. number of clients that can connect in a certain duration you can change the file:
`/etc/dnsmasq.conf`

Check line 15: 
`dhcp-range=10.0.0.10,10.0.0.200,255.255.255.0,12h`

In the example above, 190 (200-10) max. clients can connect in a duration of 12h.

After saving the file you should do: 

`service dnsmasq restart`


**Adding external storage space**

TBD

**Enabling the GUI**

TBD


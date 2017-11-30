
Certain administration actions can take place only through a terminal using the command-line. To connect to your Raspberry Pi through a terminal you should run the following command:

`ssh pi@10.0.0.1 `

(the default password is made available in the Documentation section of your MAZI Zone but you should make sure to change it)


**Changing root password**

`passwd`

**Extending the memory space**

`sudo raspi-config`

**Resetting the default URL**

`cd /root/back-end`

`sh mazi-domain.sh -d portal.mazizone.eu`

**Update to newest version**

(needs access to the Internet)

`cd /root/back-end`

`git pull`

`cd /root/portal`

`git pull`

**Adding external storage space**

TBD

**Enabling the GUI**

TBD

This is some important information that an admin of a MAZI Zone needs to keep in mind, or paper :-)

### Useful (default) URLs
* Default splash page (portal): http://portal.mazizone.eu
* Admin panel: http://portal.mazizone.eu/admin 
* Guestbook admin: http://portal.mazizone.eu:8081/#admin
* Interview archive admin: http://portal.mazizone.eu:9091/admin/
* Etherpad admin: http://portal.mazizone.eu:9001/admin/

**Note:** In addition to the above **custom URLs** of your MAZI Zone, which you can change at the "Networking" menu of the admin panel, there is a fixed URL, http://local.mazizone.eu, that is always available and can be used to access your services if you forget the custom URL. There is only one difference in the case of the admin panel for which the fixed URL is http://local.mazizone.eu:4567/admin

### Important passwords
* Admin portal username/password: mazi_admin/mazizone (to change: admin panel menu "**Admin->Password**")
* ssh password for "pi" user: mazizone (to change: command "passwd")
* wifi password: (no password by default)
* etherpad: admin/mazizone (to change: http://portal.mazizone.eu:9001/admin/settings)
* nextcloud: admin/mazizone (to change: http://portal.mazizone.eu/nextcloud/index.php/settings/user)
* wordpress: (set by the administrator during set-up)
* guestbook: admin/mazizone
* interview archive: admin/mazizone

More detailed guidelines for password management are [here](Changing-system-and-applications'-passwords)

### System architecture

With the MAZI toolkit you can transform a Raspberry Pi to a wireless access router with an integrated local web server. The following figure depicts the different wireless networks active in the "online" mode, for a better understanding of the system architecture and most important components.

![Wireless networks active in the online mode](http://www.mazizone.eu/wp-content/uploads/2019/01/wireless-figure.jpg)

**Wireless access**: the Raspberry has an integrated wireless antenna that is used by default as the wireless access point, and it corresponds to the selected wireless network name or SSID (default name: mazizone).

**Internet access**: one can connect the Raspberry Pi, as any computer, to the Internet through an ethernet cable or through WiFi, but since the integrated antenna is already used for allowing external devices to connect to the MAZI Zone, a second wireless antenna is required.

**Operating system**: The MAZI toolkit image contains the main operating system of the Raspberry Pi, which is a special version of linux. When connected through WiFi you can have access remotely through a "terminal" using the command "ssh pi@local.mazizone.eu" which gives you access to the system as the user "pi".

**Local web server**: The MAZI toolit image includes a running web server with a set of pre-installed applications which all run on the raspberry Pi (yes, inside this small SD card!) and this is why there is no need for Internet connection. Note that since v2.4.6 you can add manually new applications by connecting to the Raspberry Pi through ssh and placing a new web site in the folder /var/www/html or follow the individual installation instructions of more complex applications.

**External web server**: Since v2.4.6, you can install a MAZI server on the Internet, e.g., on VPS offered by a web hosting provider, which can collect selected monitoring data from various MAZI Zones (assuming that they are connected to the Internet themselves, even temporarily). See here the set of MAZI Zones that send monitoring data to MAZI's demo server: http://demo.mazizone.eu:4567/index_devices_map








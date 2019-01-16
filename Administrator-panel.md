
### Introduction

The Mazi toolkit Administration Panel offers customisation options for the Portal presentation as well as essential networking, application and sensor configurations.

The best way to get an idea of the functionality offered is to visit the corresponding demo page: http://demo.mazizone.eu:4567/admin noting that many of the administrative actions are restricted in the demo version.

If you have any questions or feedback please [create a new github issue](https://github.com/mazi-project/portal/issues).

### Initial set-up

When you connect for the first time to your MAZI Zone, and open a browser, you will redirected to a page (if not visit manually the page http://portal.mazizone.eu/admin) that will guide you through a series of important administration tasks: 
* Set the administrator password (Note: **"current password"** is **"1234"**)
* Set the correct date/time
* Set the network name (SSID) of your MAZI zone
* Set (optional) basic info for your MAZI Zone (to be used by the [Monitoring](Monitoring) feature)


### First tasks

* **Passwords**: All of the default passwords of your MAZI zone are public. So, anyone that knows that you run a MAZI Zone can login as administrator and have full control of it. It is highly recommended that you change all passwords if you deploy your MAZI Zone in public.

* **Storage**: It is highly recommended to expand the storage of your MAZI Zone to match the size of your SD card. For this, you need to click the option "Expand Storage" at the admin dashboard

* **Max upload size**: Your web server allows a maximum size of files to be uploaded, e.g., photos in wordpress blogs. You might need to increase the default size (2M) to fit your needs and available storage capacity.

* **Internet Access**: Note that your MAZI Zone is initially configured at the offline mode. So, if there is **Internet access available** and you have already plugged in your Raspberry Pi an additional USB WiFi adaptor or an ethernet cable, you will need to go to the "Networking" menu and change the mode to "online" (meaning both offline and Internet access) as described in more detail below.



### Admin menu

* **Username & Password**: change the basic account settings for the admin user
* **Settings**: change the time, the SQL password, and also the maximum upload size which is initially set to 2MB
* **Reboot & Shutdown**: it is safer to shutdown your MAZI Zone before unplugging it (similar to safely ejecting USB drives from your computer)
* **Check for updates**: keep your MAZI Zone up-to-date with the newest software release


### Dashboard

![](http://www.mazizone.eu/wp-content/uploads/2018/06/admin-dashboard-1024x589.jpg)

This the administrator's home, where you can take a quick look at a few important configuration parameters and the overall system's status.

More specifically, networking parameters (the number of online users, and the current SSID), the number of applications installed, the usage statistics, the number of notifications, and the current Time/Date.

Since the Raspberry Pi cannot synchronize its clock when offline, it is important to **check the Time/Date** and update it if it is not correct by pressing at the "settings" icon on the right.

The initial installation of a MAZI toolkit uses 8Gb of the available SD card and needs to be extended to make full use of the remaining space on the card. [Follow these instructions](https://github.com/mazi-project/guides/wiki/Expanding-storage-to-use-the-whole-SD-Card).

Clicking on the same icon in the other tabs leads to the corresponding configuration pages, available also in the left menu, described in detail below.

### Applications

![](http://www.mazizone.eu/wp-content/uploads/2018/06/admin-applications-instances-1024x575.jpg)

The MAZI toolkit comes with a set of pre-installed applications running by default, some inside the Apache server (e.g. Wordpress), and some as separate processes (e.g. Etherpad).

Since the administrator might wish to present a single application in different ways on the main portal page, e.g. a direct link to a Nextcloud folder for photo sharing vs. a different direct link to another Nextcloud shared folder for document sharing, running applications can have multiple "instances".

An instance is characterized by the type of the application (Nextcloud, Etherpad, etc), which will determine the corresponding colour and icon, a URL, and a custom name. These can be edited by clicking on the edit icon on the last column of each entry, and **a new instance can be added by clicking on the "+" icon**.

Instances can be easily activated/deactivated or removed, that has an immediate effect on the main portal page. It will be very easy to understand if you experiment adding and removing instances while checking at the same time the portal page!

Since version 2.3, you have the option to **use one of the applications as the main "splash page"**. For example, if you activate Wordpress you can replace the default MAZI splash page with your own custom web site, providing links to the existing applications exactly the way you want.

To be able to add an application "instance" at the default splash page, the corresponding application needs to be installed. Below the instances you can see the already installed applications, and add a custom applications that you have installed manually

![](http://www.mazizone.eu/wp-content/uploads/2018/06/admin-applications-installed-1024x575.jpg)

If you don't wish to have an application consuming unnecessarily resources you can stop it completely by pressing "stop" and start it again by pressing "play". Applications that are embedded on the Apache server (e.g., Wordpress, NextCloud) cannot be stopped.


### Networking

The administrator can easily edit the settings of the access network, namely its name, or SSID, the channel and the password (if any) by clicking on the button "Edit".

Additionally, can decide on the network mode:

**offline** means that the Raspberry Pi does not offer Internet access. Only the MAZI portal is accessible and users will be automatically redirected to this page no matter which web site they try to access.

**online** means that the local MAZI portal is available as always (http://portal.mazizone.eu), but at the same time users have also normal access to the Internet. For this mode to work properly the Raspberry Pi should be connected to the Internet either through an Internet cable or through a USB WiFi adaptor. In the latter case a "**Connect to WiFi Network**" option will be made visible through which one can choose the corresponding Internet access point. 

**managed** (not yet available): this option is similar to the dual one, but provides access to the Internet under conditions explained in a splash page, similarly to captive portals in airports, cafes, etc. 

**Note**: Since the splash page functionality does not work properly when the MAZI Zone is set to online mode, while actually offline, there is a check of this situation and the portal shifts automatically to offline mode when there is no Internet detected. See [issue 150](https://github.com/mazi-project/portal/issues/150)

### Appearance

![](http://www.mazizone.eu/wp-content/uploads/2018/06/admin-appearance-1024x747.jpg)

In this tab you can customize the appearance of the MAZI Zone portal, including colours, text, and background photo.

Most of the functionality is easy to understand and since it will be further improved in next versions we will let you try it out by yourselves and give us feedback on its usability and usefulness.

Please take the time to customize the text and photo for the specific environment where your MAZI Zone will be deployed because this can make a big difference. See also https://github.com/mazi-project/guides/wiki/Deployment-tips.

Alternatively, you could use Wordpress as the main editor for your splash page, as described above (see Applications).


### Import/Export

![Import-Export panel](http://www.mazizone.eu/wp-content/uploads/2019/01/mazi-import-export.png)

Since you might use your MAZI Zone in different situations, the administrator panel allows you to export and import a specific configuration and make it easy to shift between different contexts but also share configurations with other people.

Such configuration templates are the best way to describe specific framings (like the ones described here), and provide the background of MAZI Zone stories.

Since v2.6 it is also possible to export your whole MAZI Zone to a USB stick and import it again in a different (fresh) MAZI toolkit installation. This is particularly important for those moving from the Raspberry Pi B model to Raspberry Pi B+.

![No USB Device](http://www.mazizone.eu/wp-content/uploads/2019/01/mazi-zone-snapshot-no-USB.png)

Figure: Before placing a USB drive on your Raspberry Pi

![USB drive detected](http://www.mazizone.eu/wp-content/uploads/2019/01/mazi-zone-snapshot.png)

Figure: After placing a USB drive on your Raspberry Pi

### Monitoring

This is a new feature of the MAZI toolkit (v.2) which enables you to store data (hardware statistics, application statistics) either locally or on a remote server of your choice. 

If you activate the monitoring of data (see below), the data will be sent to the selected server. If you have not installed your own server (see here how to do this), you can send your monitoring data to MAZI's demo server: http://demo.mazizone.eu. You can see a map with all MAZI zones that send their data to a specific server in the following URL: http://demo.mazizone.eu:4567/index_devices_map (if you replace demo.mazizone.eu with the URL of that server you will see the set of MAZI Zones that send monitoring data to the corresponding server).

![Monitoring panel](http://www.mazizone.eu/wp-content/uploads/2018/12/mazi-admin-monitoring-1024x534.png)

More details about the Monitoring feature are provided [here](Monitoring)

### Notifications

As administrator of a MAZI Zone you have the option to send notifications to all connected people. You can even create templates of different types of notifications and activate/deactivate them.

![Notifications panel](http://www.mazizone.eu/wp-content/uploads/2018/12/mazi-admin-notifications.png)

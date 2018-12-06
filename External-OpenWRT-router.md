Since v.2 it is very easy to connect your MAZI Zone to an external router running OpenWRT with an ethernet cable and use this router as the Access Point (AP) of your MAZI Zone instead of the Raspberry Pi's internal WiFi antenna. This will allow you to increase the performance of your access network, and also expand its coverage.

For this you will need [this OpenWRT backup file](http://www.mazizone.eu/wp-content/uploads/2017/11/OpenWrt-mr3020.tar.gz), which will transform an OpenWRT Router (this is **tried for now only with the TP-link mr-3020**) to an Access Point (AP) for a raspberry pi board.

**ATTENTION: the latest model of TP-link MR3020 V3 is not compatible with OpenWRT! Please check the OpenWRT page for compatible routers and be patient until we update this page with more information on how the different models are supported by the MAZI toolkit.**

You will need an ethernet cable, and notice that you can power the TP-link MR3020 through the USB port of your Raspberry Pi.

Below you will find a guide in order to upload the backup file on the Router mr-3020.

!!Attention !! You should have OpenWrt firmware on Router mr-3020 (guidelines on how to do this will be made available soon).

**Backup Guide**

1) Connect the router to his power supply and plug it to your computer by ethernet
2) Go to 192.168.1.1 with your browser (in the URL tab).
3) Click System in the menu bar, and then select Backup/Flash Firmware from the list of the results. 

In Backup/Restore section select the OpenWrt-mr3020.tar file and then click the upload archive...

Your Router is ready. Now you can use that as an AP.

To connect the raspberry pi to the router, connect the router to the power through the USB port of raspberry pi. Then plug it with raspberry pi by ethernet cable.

Browse the Admin Panel of the mazizone toolkit (portal.mazizone.eu/admin), go to Networking in the left menu, and then you will be able to see the choice Toggle Device, through which you can start an AP in a router device.
When you choose the Toggle Device option the router activates an AP with ssid: **mazizone-OpenWrt**. 
You should connect to that network in order to have access to the main portal page of the mazizone toolkit.

Unfortunately, every time you want to change device of AP between raspberry pi and router, you should reconfigure the WIFI AP settings. BUT, for MAZI toolkit images after v.2, that configurations are automatically being transferred between two devices. So when you change device the WIFI AP settings remain the same.


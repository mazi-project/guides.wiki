

It is really easy to install and deploy a MAZI Zone:

1) Buy a Raspberry Pi 3 B+ (**ATTENTION**: MAZI toolkit [versions](Version-history) **earlier than v3** are not compatible with the B+ model), MicroSD card (16GB or higher, class 10 speed or higher), and optionally a **compatible** USB adapter with external antenna (it will allow you to use the "online" mode, offering both offline applications and Internet access through your Raspberry Pi). See: https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/

2) **[Download](http://nitlab.inf.uth.gr/mazi-img/mazizone-latest.zip)** the latest MAZI toolkit image and unzip it, and [copy it to your MicroSD card](https://github.com/mazi-project/guides/wiki/Copy-image-to-SD-card). Check the [Version History of the MAZI toolkit](https://github.com/mazi-project/guides/wiki/Version-History). 

3) Put the MicroSD card (and optionally the USB WiFi adaptor) in your Raspberry Pi, plug it, connect with your device to the network name or SSID, **"mazizone"**, open any browser, go to http://portal.mazizone.eu/ if not automatically redirected, and follow the initialization steps (setting of the administrator's, mazi_admin, password; the WiFi name, SSID; and correct time).

4) Visit the admin page at **http://portal.mazizone.eu/admin** and configure your MAZI Zone as described here: https://github.com/mazi-project/guides/wiki/Administrator-panel

5) Visit http://portal.mazizone.eu to check the local web page to which the people connected to your MAZI Zone will be automatically redirected after you click "Enter" in the splash page of the captive portal. By default the MAZI Zone is set to "offline" mode but if you connect your Raspberry Pi to the Internet (either with the ethernet cable or a second WiFi dongle) you can choose also to offer Internet access by setting the MAZI Zone to "online" model. The default URL is "portal.mazizone.eu", but you can change this in the "Networking" page of the admin panel.

Simple guidelines for the installation and configuration process are available also here: 
http://www.mazizone.eu/toolkit_guidelines/

### Online version

You can also try an online demo version of the MAZI Zone:

*   From a user perspective: http://demo.mazizone.eu:4567/index
*   From an admin perspective: http://demo.mazizone.eu:4567/admin/

And more documentation is available here: https://github.com/mazi-project/guides/wiki
It is really easy to install the Mazi Toolkit and activate a MAZI Zone:

1) Get a Raspberry Pi 3 B or B+, MicroSD card (16GB or larger, class 10 speed or higher) and a [**compatible** USB WLAN adapter](https://github.com/mazi-project/guides/wiki/Products) (needed for online mode w/ wireless internet access if ethernet access is not possible). See: https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/

2) **[Download](http://nitlab.inf.uth.gr/mazi-img/mazizone-latest.zip)** the latest MAZI toolkit image to your PC unzip it and [flash it to your MicroSD card](https://github.com/mazi-project/guides/wiki/Copy-image-to-SD-card). (**ATTENTION**: The PI 3 B+ requires [V 3.*](Version-history) ) 

3) Insert the MicroSD card (and optionally the USB WLAN adaptor) into your Raspberry Pi and power up. Scan and connect your device to the network, (SSID) **"mazizone"**. Visit http://portal.mazizone.eu/ in any web browser and follow the initialization steps offered to set the administrator's, **mazi_admin**, password; SSID; date/time; and context info (optional).

4) Visit the admin page at **http://portal.mazizone.eu/admin** and configure your MAZI Zone as described here: https://github.com/mazi-project/guides/wiki/Administrator-panel

5) Visit http://portal.mazizone.eu to review the portal web page. All fresh connections to a MAZI Zone must first 'enter' via the splash page of a captive portal before being automatically redirected. Administrators can set online mode to manage internet gateway access via ethernet cable or USB WLAN adapter.

Simple guidelines for the installation and configuration process are also available here: 
http://www.mazizone.eu/toolkit_guidelines/

### Online version

You can also try an online demo version of the MAZI Zone:

*   From a user perspective: http://demo.mazizone.eu:4567/index
*   From an admin perspective: http://demo.mazizone.eu:4567/admin/

And more documentation is available here: https://github.com/mazi-project/guides/wiki


It is really easy to install and deploy a MAZI Zone:

1) Buy a Raspberry Pi 3 B (**ATTENTION**: The new Raspberry Pi 3 B+ is not yet compatible with the MAZI toolkit), MicroSD card (16GB or higher, class 10 speed or higher), and optionally a **compatible** USB adapter with external antenna (it will allow you to use the "dual" mode, offering both offline applications and Internet access through your Raspberry Pi). See: https://www.raspberrypi.org/products/raspberry-pi-3-model-b/

2) **[Download](http://nitlab.inf.uth.gr/mazi-img/mazizone-latest.zip)** the latest MAZI toolkit image and unzip it, and [copy it to your MicroSD card](https://github.com/mazi-project/guides/wiki/Copy-image-to-SD-card). Check the [Version History of the MAZI toolkit](https://github.com/mazi-project/guides/wiki/Version-History). 

3) Put the MicroSD card (and optionally the USB WiFi adaptor) in your Raspberry Pi, plug it, connect with your device to the network name or SSID, **"mazizone"**, open any browser, go to http://portal.mazizone.eu/ if not automatically redirected, and follow the initialization steps (setting of the administrator's, mazi_admin, password; the WiFi name, SSID; and correct time).

4) Visit the admin page at **http://portal.mazizone.eu/admin** and configure your MAZI Zone as described here: https://github.com/mazi-project/guides/wiki/Administrator-panel

5) Visit http://portal.mazizone.eu to check the local web page to which the people connected to your MAZI Zone will be automatically redirected, when in **"offline"** mode. In **"dual"** mode your users will be automatically connected to the Internet and have to type themselves the address, URL, of the local network (it would help to put a poster to inform them about the existence of a local network). The default URL is "portal.mazizone.eu", but you can change this in the "Networking" page of the admin panel.

6) Perform two important administration actions (i.e., change of password and memory expansion) through a terminal or direct access to the Raspberry Pi as described here: https://github.com/mazi-project/guides/wiki/Command-line-administration

More detailed guidelines of the installation and configuration process are available also here: 
http://www.mazizone.eu/toolkit_guidelines/

### Online version

You can also try an online demo version of the MAZI Zone:

*   From a user perspective: http://demo.mazizone.eu:4567/index
*   From an admin perspective: http://demo.mazizone.eu:4567/admin/

And more documentation is available here: https://github.com/mazi-project/guides/wiki
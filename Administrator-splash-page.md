
An automatic splash page will appear when someone first connects to a MAZI zone. This will happen if the MAZI zone is in either **offline** or **online** mode (with some exceptions for some devices*). The splash page uses the open source package [nodogsplash](https://openwrt.org/docs/guide-user/services/captive-portal/wireless.hotspot.nodogsplash).

![The default splash page, showcasing all active instances of the MAZI Zone](http://www.mazizone.eu/wp-content/uploads/2019/01/mazi-zone-splash-page.png)

_Figure: The default splash page, showcasing all active instances of the MAZI Zone_

We recommend you customise the splash page to make it more relevant to your local context. Think about what your community of users would like to know when first connecting. Even just adding a local photo will help make your MAZIzone more friendly.

**Note:** For now, customization of the splash page can happen only manually using the command line (as described below) but we are working hard to add a user-friendly customization interface in the MAZI admin panel.

**Note:** The splash page is always available at the following URL: http://local.mazizone.eu:4567/splash

## Command line guide

If you have the technical skills, and are comfortable with [command-line administration](https://github.com/mazi-project/guides/wiki/Command-line-administration), you can edit the splash page as follows.

First, remote login to your MAZIzone.

 The splash page is located at:

`/root/portal/views/splash.erb`

If you wish to include images or videos on the splash page, they should be placed in the following directory:
`/home/pi/content/splash/images/`

These images or videos should be referenced in the splash.erb file as (e.g.):
`images/filename.jpg`

The command to copy the splash.erb file from/to your computer to/from the Raspberry Pi is the following:
- from the Raspberry Pi to your computer: 

`scp pi@10.0.0.1:/root/portal/views/splash.erb ./`

- from your computer back to the Raspberry Pi (when in the folder where the file is located):

`scp ./splash.erb pi@10.0.0.1:/home/pi/`

**Note:** You can only copy files remotely to the /home/pi directory, and not to the final destination. Once you have copied over the files to the /home/pi directory, you should connect with ssh and move files, with root permissions, to the right directory, in this case "/root/portal/views/".

**Note:** When you update your MAZI Zone, the splash.erb is replaced by the default one, so make sure to make a local copy before the update.



## Splash page behaviour in different devices

Unfortunately, different devices behave differently in treating a captive portal's splash page, and this behaviour changes over time through updates of both the devices software but also of the nodogsplash (and other) frameworks.

Here are some tips that could help you make the best administrative decisions and communicate best the expected behaviour to your users:
- Many operating systems are using a special, limited, browser to show the splash page, which needs to be closed for a good user experience. Then a proper browser needs to be opened and the local URL to be manually entered. We are working to communicate this better in future versions of the toolkit. See https://github.com/mazi-project/portal/issues/158

- The splash page behaviour is in most cases much better when the MAZI Zone is online. 

- The worst behaviour appears when you have set a MAZIZone to "online" mode without it being actually connected to the Internet. For this, you are not allowed to set the online mode when your MAZIZone is not connected, but if this happens afterwards you could enter this undesirable mode of operation. See https://github.com/mazi-project/portal/issues/150

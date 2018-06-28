
Since version 2.5.3 an automatic splash page appears when someone connects to a MAZI zone both in offline and dual mode (with some exceptions for some devices*). This uses the open source package [nodogsplash](https://openwrt.org/docs/guide-user/services/captive-portal/wireless.hotspot.nodogsplash).

We are preparing a page that will allow administrators to customize this splash page, and you can follow the link above to the nodogsplash project for further information.

If you have the technical skills, and are comfortable with [command-line administration](https://github.com/mazi-project/guides/wiki/Command-line-administration), the splash page is located at:

`/etc/nodogsplash/htdocs/splash.html`

Any photos or images to be included in the splash page should be placed in 

`/etc/nodogsplash/htdocs/images/`

_* Exceptions where some devices don't pick up the splash page:_
_(put the details here)_
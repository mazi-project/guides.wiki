
**Note:** When you report bugs please make sure to include the basic set-up (MAZI toolkit version, offline or dual mode, and Raspberry Pi, SD card, & USB antenna models) and other useful information to make it easier for us to trace the problem.


**MAZI Zone suddenly stopped working**

It is not very rare that SD cards fail and for this it is very important to always properly shutdown your Raspberry Pi before you unplug it. It is also recommended to buy an SDcard of better than average quality.

**Internet connection with USB WiFi adaptor is not working**

Check if your USB WiFi adaptor is in the list of tested adaptors: https://github.com/mazi-project/guides/wiki/Products and if it is properly connected to a local WiFi with Internet access. You might want to check this connection first connecting directly to this access point with your laptop.

**The MAZI toolkit image is not properly copied to the microSD card**

The SD card might be damaged, try with a new card and make sure you follow correctly the guidelines for copying the image here: https://github.com/mazi-project/guides/wiki/Copy-image-to-SD-card

**I forgot the administrator "mazi_admin" password**

You have to login to your Raspberry through ssh to be able to reset your web **mazi_admin** password with these commands: 

`sudo su`

`cd /root/back-end`

`sh mazi-resetpswd.sh`

(the default ssh password of the user *pi* should also change through the command "passwd", and you should be very careful not to forget this one because it cannot be reset!)

(if your MAZI Zone is of version before v.2 you might want to check also the solution to this issue: https://github.com/mazi-project/portal/issues/59)

**I forgot the WiFi password**

There are different ways to recover your WiFi password depending on the operating system, which are easy to find online, but this is not always easy. If you cannot recover your password this way, and you are not connected to your MAZI Zone already, you can edit directly the file "/etc/hostapd/hostapd.conf" on your raspberry Pi. More detailed guidelines on how to do this without ssh access will be made available soon.


**I forgot the ssh password**

This is the most important password and you shouldn't forget it otherwise you will not be able to login to your Raspberry Pi through ssh and reset the other passwords. 

If you do forget your ssh password, it is advisable to make a back-up of your MAZI zone through the web admin interface and reflash your SDcard, which will reset your ssh password to the default one (don't forget to change it to a new password that you will remember!). Then you can upload your configuration and content back to the newly installed image.


**My MAZI Zone stopped working properly after an update**

First, make sure that you wait enough time for the update to finish before you reboot your Raspberry Pi. 

If you update directly from older versions of the toolkit there is a chance that some incompatibility exists since it is difficult to check all the updates from all versions taking into account all possible statuses of a MAZI Zone.

To avoid losing information, it is recommended to make a back-up of your MAZI Zone before updating, especially if the update skips more than one versions of the toolkit.

** I cannot enter my MAZI Zone and I want to recover my files **

In case you have tried everything and you cannot connect to your MAZI Zone, you can take out the SD card and recover some important files, which you can find in these directories:

- NextCloud: /var/www/html/nextcloud/data/admin/files/
- Interview archive:  /var/www/html/mazi-princess/src/server/nodes/files/
- Guestbook: /var/www/html/mazi-board/src/files/




In the following we include some additional tips from our experience using the pre-installed applications on the MAZI toolkit image, whose online demo version you can also try out by yourself here: http://demo.mazizone.eu:4567/index


### Interview archive

You can download the MAZI recorder app for Android from this link:
https://github.com/lutzer/MaziRecorderAndroid/raw/master/MaziRecorder.apk
(you will need to allow the installation of apps from third parties)

The app for iPhone and more detailed documentation coming soon ...


### Guestbook

Detailed documentation for the MAZI Guestbook application is available here: https://github.com/mazi-project/guestbook/wiki/

### Etherpad

Etherpad is a collaborative writing tool. Several MAZI users can log in to the same document (either individually, or at the same time) and write into the same document (known as a 'pad'). The basic installed etherpad comes with a number of formatting tools like many word processors. You can add further functionality by downloading additional plug-ins.
## Etherpad tips

**Standard usage:**

The menu items of etherpad are not very self-explanatory. These are three important functions (whose corresponding menu items are depicted in the Figure below):
* You can "remove" the special highlight colour of a selected text by clicking on the "Clear Authorship colours" button (it looks like a "crossed" eye)
* You can download locally any file (or **pad**) by clicking on the "two arrows" button

![etherpad menu items](http://nethood.org/photos/mazi/toolkit-screenshots/mazi-toolkit-guidelines-etherpad-menu.png)

Feel free to explore the other menu items :-)

Etherpad transforms immediately URLs to clickable links and thus makes it very easy to **create new pads by editing a URL address and clicking on it**. You can do the same directly on your browser's address bar.

**Administrator tips:**

It will make it easier for your MAZI zone users if you create an index pad yourself and make it the "default" etherpad page by changing the URL in the applications area of the admin panel, when you manage to login. People could be invited to create their own pads, and add their link in that index page, which will be also "commentable" and make it easier to navigate the available pads on the server.

For example, http://demo.mazizone.eu:9001/p/index-example

Etherpad works well when there is someone that "cleans" the text from time to time and if there are suitable "index" pages that organize the different available pads.



### Nextcloud tips

**Standard usage:**

Many people get confused by the fact that when you click on the folder icon, this is only "selected" but to "enter" you have to click on the folder name (as it works with Dropbox).

For iPhone users, there is often a problem with uploading photos, which are all named image.jpg. So, if one uploads more than one photo, there is a pop-up window which asks whether it should replace or not the previous photo, and in some iPhone models this pop-up window is not fully visible and the user cannot make a choice. In this case, the solution is to upload photos one be one, and rename them everytime on nextcloud.


**Administrator tips:**

An easy way to introduce your users to the Nextcloud application is to create a shared editable folder and create a direct link to it, as a separate application. This will allow anyone to share easily files without having to enter a username and password. 

More specifically, after you login as admin in Nextcloud, you click on the "sharing" panel of the folder and check the box "Share link", and then "Allow upload and editing" (see Figure below). 

![creating an editable shared file in Nextcloud](http://nethood.org/photos/mazi/toolkit-screenshots/toolkit-guidelines-nextcloud-shared-folder.png)

The link that appears between these two checkboxes can now be pasted at the URL of a new application at the [Administrator panel](https://github.com/mazi-project/guides/wiki/Administrator-panel).

It might also help to create separate folder for different types of files (photos, slides, videos) to make it easier to direct people on what type of content is expected and make it easier to browse.

If you need to use the content uploaded to your shared nextcloud folder in other applications, the files are accessible through the following path: **/var/www/html/nextcloud/data/$user$/files/**. So, for example, for the user "mazi" and the folder audio/ the path would be: /var/www/html/nextcloud/data/mazi/files/audio/

In order to **create new users** in Nextcloud, you have to be connected to the Internet or manually synchronize the time and date between the Raspberry and the Nextcloud application.

### Framadate

Framadate, https://framadate.org/, is an open-source alternative to Doodle from Framasoft: https://framasoft.org/, and it is very straightforward to use.


### Admin access to applications

Etherpad: http://local.mazizone.eu:9001/admin/
user: admin password: mazizone

NextCloud: http://local.mazizone.eu/nextcloud/index.php/login
user: admin password: mazizone

Guestbook: http://local.mazizone.eu:8081/#admin
user: admin password: mazizone

Interview Archive: http://local.mazizone.eu:9091/admin/ 
user: admin password: mazizone



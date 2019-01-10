NextCloud is one of the most advanced self-hosted application used more and more as a mainstream cloud service with a wide range of integrated add-on applications, like Photo Gallery, Calendar, Collective Editing, and more, under development.

Check also the up-to-date documentation provided by NextCloud here: https://docs.nextcloud.com/server/stable/user_manual/index.html

In the following some tips based on our experience with the NextCloud as part of the MAZI toolkit are provided:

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


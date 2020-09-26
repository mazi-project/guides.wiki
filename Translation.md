
Since v.3, the MAZI interface is offered in multiple languages.

It would be highly appreciated if you contribute to the collective translation effort at Translate Wiki:
https://translatewiki.net/wiki/Translating:MAZI_Toolkit

# How to manually add a language

For each language there is a .yml file in folder locales inside the portal ([folder](https://github.com/mazi-project/portal/tree/master/locales)). Since those files are automatically updated from translatewiki, the most updated files are only on the master branch. So you will need to download this file and save it inside your raspberry device in /root/portal/locales/name.yml. For example, for German the file is [de.yml](https://github.com/mazi-project/portal/blob/master/locales/de.yml). After you update this file, 
in order to add it to the portal you will need to edit the code inside this ruby file [/root/portal/lib/helpers/mazi_locales.rb](https://github.com/mazi-project/portal/blob/stretchDev/lib/helpers/mazi_locales.rb). On line 6 you will need to add your language file name (without the .yml) in the array. For example, for German you will need to add :de . If there are special characters in your filename, you must use the .to_sym method, as you can see on the existing array zh-hans has been added as 'zh-hans'.to_sym. 

If you can't see the language you added in the dropdown menu that means that the name of the language is different in the css used to show the language name ([Languages for Bootstrap 3](http://usrz.github.io/bootstrap-languages/)). In that case you will need to identify the specific language class for that css and then make a special case on the files bellow:
* [views/admin_main_menu.erb](https://github.com/mazi-project/portal/blob/stretchDev/views/admin_main_menu.erb): lines 20 and 144
* [views/index_main_menu.erb](https://github.com/mazi-project/portal/blob/stretchDev/views/index_main_menu.erb): lines 54 and 102

For example in this particular case :zh-hans is converted to zh.

**Important!!** This procedure will break the update system since you will be changing the code, so the update mechanism won't be able to pull code from github.
# Using a UNetbootin Plugin

**1.** First, [download](http://sourceforge.net/project/showfiles.php?group_id=222386) the latest version of UNetbootin [(for Windows)](http://unetbootin.sourceforge.net/unetbootin-windows-latest.exe) [(for Linux)](http://unetbootin.sourceforge.net/unetbootin-linux-latest)

**2.** Next, [download a plugin](listcustomversion) to the same directory that you have the UNetbootin executable in. 

**3.** Then, run the UNetbootin executable, and if all went well, the plugin should be loaded and you should see the customized version, such as this: 

![Imported from wikispaces](/raw-attachment/wiki/MiscWikiFiles/unetbootin-custom.png)

## Troubleshooting

If something isn't working correctly, try renaming the plugin to "unetbootin_custom.qm" or "unetbootin_custom_en.qm" (&lt;\-- substitute en with your locale here), copy the plugin and UNetbootin executable to your desktop, make sure there aren't other ".qm" files on it, and rerun the UNetbootin executable. 

If this procedure works with the [standard plugin example](http://unetbootin.wiki.sourceforge.net/space/showimage/unetbootin_ubuntu_en.qm) but not with the one you're using, it's an issue with the plugin itself, not UNetbootin; if you created the plugin please refer to the guide for [Building a UNetbootin Plugin](createplugin). 

# See Also

# 

[Building a UNetbootin Plugin](createplugin)   
[Building a Custom UNetbootin Version](buildcustomversion)   
[List of Custom UNetbootin Versions and Plugins](listcustomversion) (_publicly editable_) 

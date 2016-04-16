![](http://i.imgur.com/0tvePNZ.png)


If you are looking to automate your DuckieTV show-downloading for use with a media center, then I can recommend using FileBot.

Filebot is a file management system that runs under Java RE, so has multi-platform support, and paired with the Groovy script AMC, you can pretty much do anything automatically with your TV show files as soon as they are downloaded by your torrent Host.

The Filebot web site has set-up instructions for all the Torrent Hosts that DuckieTV can connect to, µTorrent, qBitTorrent,  Deluge, Transmission, and Vuze.


To help you get started, I am going to show you how I have set up FileBot for my personal use on my Windows 7 platform. It should be fairly easy then for you to do the same for any other platform, and with a little bit of reading, you can learn to customize the AMC script parameters to suit your personal file renaming needs.

###Pre requisites:###
- FileBot. [Get the latest version at the official download site here](https://www.filebot.net/)
- Java RE. The FileBot installer will automatically download this if it is required.
- AMC. The latest Groovy script is fetched automatically when you invoke Filebot from your Torrent Host.

###Documentation###
- [FileBot](https://www.filebot.net/)
- [Automated Media Center](http://www.filebot.net/forums/viewtopic.php?f=4&t=215#p1561)
- [AMC default formats](https://www.filebot.net/forums/viewtopic.php?f=5&t=2#p51)

###My TV show naming preferences###
I keep my shows in the `D:/TV/` folder, and organize the shows by Series-name folders, and episodes by s00e00 titles.   
The file naming scheme looks something like this:
`D:\TV\Archer\s04e02 The Wind Cries Mary.mp4`   
But you can change this scheme to suit your needs just by altering the AMC parameters.

###My µTorrent set up for Filebot###
- Start µTorrent, select the *preferences menu*, then the *advanced, Run Program* entry, and paste the following in the *Run this program when a torrent changes state* box.
![](http://i.imgur.com/jd6YX0B.png)
```
"C:\Program Files\FileBot\filebot.launcher.exe" -script "C:/program files/filebot/amc.groovy" --action move -non-strict -no-xattr --log-file "d:/tv/amc.log" --filter "age < 14|| !model.any{ it.age < 14}" --def "@d:/TV/amc_args.txt" "ut_state=%S" "ut_title=%N" "ut_kind=%K" "ut_file=%F" "ut_dir=%D"
```

###My AMC set up for FileBot###
If you are looking to organise your DuckieTV shows for use with a media center, then I can recommend using FileBot.

FileBot is a file organiser and renamer that runs under Java RE, and paired with the Groovy script AMC, you can manage your TV show files as soon as they are downloaded by your torrent Host.

The Filebot web site has set-up instructions for most of the Torrent Hosts that DuckieTV can connect to: µTorrent, qBitTorrent, Deluge, Transmission, and Vuze. The exception is Tixati, but that will probably be available soon too.


To help you get started, I am going to show you how I have set up FileBot for my personal use on my Windows 7 platform, and with a little bit of reading, you can learn to customize the AMC script parameters to organise your personal TV show files.

###Pre requisites:###
- FileBot **4.6.1+**. [Get the latest version at the official download site here](https://www.filebot.net/#download)
- Java RE **8 Update 74+**. The FileBot installer will automatically download this if it is required.
- AMC. The latest Groovy script is fetched automatically when you invoke Filebot from your Torrent Host.

###Documentation###
- [FileBot](https://www.filebot.net/)
- [Automated Media Center](https://www.filebot.net/forums/viewtopic.php?f=4&t=215)
- [AMC FAQ](http://www.filebot.net/forums/viewtopic.php?f=3&t=7)
- [AMC default formats](https://www.filebot.net/forums/viewtopic.php?f=5&t=2#p51)
- [AMC Usage and Examples](https://www.filebot.net/forums/viewtopic.php?f=4&t=5)

###My TV show naming preferences###
I keep my shows in the `D:/TV/` folder, and organize the shows by Series-name folders, and episodes by s00e00 titles.   
My file naming scheme looks something like this:
`D:\TV\Archer\s04e02 The Wind Cries Mary.mp4`   
But you can change this scheme to better suit your needs just by altering the AMC parameters. See [AMC default formats](https://www.filebot.net/forums/viewtopic.php?f=5&t=2#p51) for examples.


###My µTorrent set up for Filebot###
- Setup µTorrent directories.  
On the µTorrent *Preferences, Directories* page I've set up µTorrent to move all files to a unique folder when downloading is completed. This makes it easier for FileBot to find work.
![](http://i.imgur.com/SA3erjR.png)

- Setup µTorrent to run FileBot.  
On the µTorrent *Preferences, Advanced, Run Program* page, paste the following in the *Run this program when a torrent changes state* box.
![](http://i.imgur.com/jd6YX0B.png)

To process everything as TV shows
```
"C:\Program Files\FileBot\filebot.launcher.exe" -script fn:amc --action move -non-strict -no-xattr --log-file "d:/tv/amc.log" --filter "age < 14|| !model.any{ it.age < 14}" --def "@d:/TV/amc_args.txt" "ut_state=%S" "ut_title=%N" "ut_kind=%K" "ut_file=%F" "ut_dir=%D"
```   
The *Filebot.launcher.exe* is the non-gui version of the program. If you want the console to pop up then use *Filebot.exe*.   
The *filter* parameter restricts the fetching of episodes names from theTVDB.com to those within the last 14 days to improve file name auto-detection matching and performance.

To process TV, Movies, Anime, Music
```
"C:\Program Files\FileBot\filebot.launcher.exe" -script fn:amc --action move -non-strict -no-xattr --log-file "d:/tv/amc.log" --def "@d:/TV/amc_args.txt" "ut_label=%L" "ut_state=%S" "ut_title=%N" "ut_kind=%K" "ut_file=%F" "ut_dir=%D"
```   


###My AMC set up for FileBot###
The `D:/TV/amc_args.txt` file contains the parms to tell AMC what to do

To process everything as TV shows
```
ut_label=TV
ut_state_allow=11
unsorted=n
music=n
artwork=n
extras=n
skipExtract=y
clean=y
seriesFormat=d:/TV/{n.sortName('$2, $1').replaceTrailingBrackets()}/s{s.pad(2)}e{e.pad(2)} {t.replaceAll(/[!?.]+$/).replaceAll(/[`´‘’?]/, "'").lowerTrail()}
```
My personal AMC script processes everything as TV shows, runs only when the µTorrent download state is *Final*, which means files are left alone until seeding is completed.
I don't bother with artwork, extras, subtitles or archives. All other files in the downloaded torrent directory are deleted after the show is renamed and moved to its final folder.
Reminder: this is an example only. If you want to handle movies, anime and music files, you will need to make adjustments, see the example below.

To process TV, Movies, Anime, Music
```
ut_state_allow=11
unsorted=y
music=y
artwork=y
extras=y
skipExtract=n
clean=y
seriesFormat=D:/TV/{n.sortName('$2, $1').replaceTrailingBrackets()}/s{s.pad(2)}e{e.pad(2)} {t.replaceAll(/[!?.]+$/).replaceAll(/[`´‘’?]/, "'").lowerTrail()}
movieFormat=X:/AVI/{n} ({y}) {vf} {ac}{af}
animeFormat=A:/Anime/{primaryTitle}/{primaryTitle} - {sxe} - {t.replaceAll(/[!?.]+$/).replaceAll(/[`´‘’ʻ]/, /'/).replacePart(', Part $1')}
musicFormat=M:/Music/{n}/{album+'/'}{pi.pad(2)+'. '}{artist} - {t}
unsortedFormat=U:/Unsorted/{file.structurePathTail}
```


###Problems?###
To quote Bart Simpson, 
>I didn't do it. Nobody saw me do it. You can't prove anything!

- For testing your set up, you can do a *Dry Run* by changing the `--action move` parm to `--action test`.   

- If you want to keep seeding, but also want to get the show copied and renamed for viewing, 
  - change the parm to `--action copy`
  - delete the `ut_state_allow=11` from the `amc_Args.txt` file
  - change `clean=y` to `clean=n` 
  - move the µTorrent *Run Program* command from the *Run this program when a torrent changes state* box to the *Run this program when a torrent finishes* box.

- If you regularly download shows that were broadcast more that two weeks ago, remove the `--filter "age < 14|| !model.any{ it.age < 14}"` from the µTorrent *Run Command*.

- The FileBot website has an extensive forum with lots of helpful threads and you can ask for help there. [http://www.filebot.net/forums/](http://www.filebot.net/forums/)


- If there is an error with this presentation then kindly raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
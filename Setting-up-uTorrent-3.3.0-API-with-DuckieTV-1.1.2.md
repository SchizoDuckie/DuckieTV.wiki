![](http://i.imgur.com/0tvePNZ.png)
This is a step by step guide on how to set up **DuckieTV**'s API to connect with **&micro;Torrent 3.3.0+**.

**Note:** DuckieTV can only connect with the API of the **Windows** version of &micro;Torrent. Regular tests performed so far show that the &micro;Torrent of the other platforms (Mac, Linux, Android) will not connect successfully with DuckieTV. Sorry.
 
This guide is based on my **Windows 7** platform, but it should hold true across the other Windows platforms (more or less).

###Pre requisites:###
&micro;Torrent **3.3.0** *or newer*. [Get the latest version at the official download site here](https://www.utorrent.com/)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)

###configure &micro;Torrent###
- there is no special configuration required. Once you have installed **&micro;Torrent**, start it up.

Start up **DuckieTV** and
###connect DuckieTV with &micro;Torrent.###
- Start up DuckieTV and click on the **micro;Torrent** Icon
![](http://i.imgur.com/jW1va34.png)

- click on the **Yes** button of the &micro;Torrent **allow authorisation** dialogue.
![](http://i.imgur.com/ZIr1skY.png)

- you are connected!
![](http://i.imgur.com/J89f7Tq.png)
If all went well, you should see a green dot next to the **&micro;Torrent Icon** on the left hand side.

###Problems?###
- Sometimes, usually after &micro;Torrent has performed a program upgrade, DuckieTV no longer connects successfully. 
  - Click on the **micro;Torrent** Icon
  ![]()
  - and then click on the **Clear Authorisation** button.
  ![]()
  - this will delete the old authorisation and request a new one. When you get the &micro;Torrent dialogue to **allow authorisation**, click the **yes** button to establish a new connection.
  ![]()

- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
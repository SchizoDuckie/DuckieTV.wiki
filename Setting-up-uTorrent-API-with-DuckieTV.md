This is a step by step guide on how to set up **DuckieTV** to connect with the **API** of **&micro;Torrent**.

***
## ALERT
DuckieTV can only connect to &micro;Torrent up to version **3.5.1** via this API interface. Versions newer than this will no longer connect due to security changes the utorrent team have made.     
To connect to **3.5.3 and newer**, use the DuckietV WEBUI integration. [Read this guide](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-uTorrent-Web-UI-with-DuckieTV).

***

**Note:** DuckieTV can only connect with the API of the ![](http://i.imgur.com/G5EOTeN.png)**Windows** version of &micro;Torrent.    
Tests performed on other platform's &micro;Torrent (![](http://i.imgur.com/mntPFcL.png)OSX, ![](http://i.imgur.com/Tm3GZN1.png)Linux, ![](http://i.imgur.com/5UwmRVR.png)Android) have been unsuccessful so far. Sorry.

**Note 2:** The API only works if &micro;Torrent is running on the same computer as DuckieTV. 

But don't despair. If you are using ![](http://i.imgur.com/mntPFcL.png)OSX, ![](http://i.imgur.com/Tm3GZN1.png)Linux, ![](http://i.imgur.com/5UwmRVR.png)Android, or have &micro;Torrent running on another computer, then you can still connect your DuckieTV with &micro;Torrent by using the WEB UI. [Read this guide](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-uTorrent-Web-UI-with-DuckieTV).
 
This guide is based on my **Windows 7** platform, but it should hold true across the other Windows platforms (more or less).

### Pre requisites:
&micro;Torrent **3.3.0 to 3.5.1**. ~~[Get the latest version at the official download site here](https://www.utorrent.com/)~~

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)

### Documents
Support for uTorrent can be found at http://help.utorrent.com/    
***
### configure &micro;Torrent
- there is no special configuration required. Once you have installed **&micro;Torrent**, start it up.

Start up **DuckieTV** and
### connect DuckieTV with &micro;Torrent.
- Start up DuckieTV and click on the **&micro;Torrent** Icon
![](http://i.imgur.com/T4D8WdE.png)

- click on the **Yes** button of the &micro;Torrent **allow access** dialogue.    
![](http://i.imgur.com/UUoIOGq.png)

- you are connected!
![](http://i.imgur.com/m3Ayiyb.png)
If all went well, you should see a green dot next to the **&micro;Torrent Icon** on the left hand side.

### Problems?
- Sometimes, the authorisation token that DuckieTV needs to issue commands to &micro;Torrent expires, or is invalidated, as can happen for instance, after &micro;Torrent has performed a program upgrade. To fix this you can    
  - Click on the **&micro;Torrent** Icon    
![](http://i.imgur.com/T4D8WdE.png)
  - and then click on the **Clear &micro;Torrent Authorisation** button.   
![](http://i.imgur.com/mCvQfvF.png)
  - this will delete the old authorisation and request a new one. When you get the &micro;Torrent **allow access** dialogue, click the **Yes** button to establish a new authorised connection.    
![](http://i.imgur.com/UUoIOGq.png)

- Not connecting yet? Try shutting down DuckieTV and starting it up again.   

- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.   
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
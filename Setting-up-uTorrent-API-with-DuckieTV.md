This is a step by step guide on how to set up **DuckieTV** to connect with the **API** of **&micro;Torrent**.

***
## ALERT
As of &micro;Torrent version **3.5.3** DuckieTV can no longer connect via this API by default. You will first have to enable port **10000** on your &micro;Torrent app's WEBUI settings page, because of security changes that the BitTorrent team have made.      
Or you could switch to using the DuckieTV WEBUI integration. [Read this guide](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-uTorrent-Web-UI-with-DuckieTV).

***

**Note:** DuckieTV can only connect with the API of the ![](http://i.imgur.com/G5EOTeN.png)**Windows** version of &micro;Torrent.    
Tests performed on other platform's &micro;Torrent (![](http://i.imgur.com/mntPFcL.png)OSX, ![](http://i.imgur.com/Tm3GZN1.png)Linux, ![](http://i.imgur.com/5UwmRVR.png)Android) have been unsuccessful so far. Sorry.

**Note 2:** The API only works if &micro;Torrent is running on the same computer as DuckieTV. 

But don't despair. If you are using ![](http://i.imgur.com/mntPFcL.png)OSX, ![](http://i.imgur.com/Tm3GZN1.png)Linux, ![](http://i.imgur.com/5UwmRVR.png)Android, or have &micro;Torrent running on another computer, then you can still connect your DuckieTV with &micro;Torrent by using the WEB UI. [Read this guide](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-uTorrent-Web-UI-with-DuckieTV).
 
This guide is based on my **Windows 7** platform, but it should hold true across the other Windows platforms (more or less).

### Pre requisites:
Windows &micro;Torrent **3.3.0** or newer. [Get the latest version at the official download site here](https://www.utorrent.com/)

~~DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     


### Documents
Support for uTorrent can be found at http://help.utorrent.com/    
***
### configure &micro;Torrent 3.3.0 to 3.5.2
- there is no special configuration required. Once you have installed **&micro;Torrent**, start it up.

### configure &micro;Torrent 3.5.3 and newer
- Click on the **Options** menu entry and select **Preferences**    
![](http://i.imgur.com/nwYP02z.png)

- Now click on **Advanced** to expand the list    
![](http://i.imgur.com/Rn9nUqG.png)

- And then click on **Web UI** to bring up its configuration panel    
![](http://i.imgur.com/BZfxEfw.png)

- Click on the **Enable Web UI** check box   
![](https://i.imgur.com/LyQDmvG.png)

- Next, enable the **Alternative Listening Port** by clicking on the check box, and set the port to **10000**.    
![](https://i.imgur.com/gVueEKQ.png)

- Now click on the **Apply** and **OK** buttons to save your settings.    
![](https://i.imgur.com/JTFfo2U.png)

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
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound qBt port? Do you need to add a permission rule?
- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.   
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
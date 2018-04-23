![](https://i.imgur.com/0tvePNZ.png)

This is a step by step guide on how to set-up **tTorrent** with DuckieTV.     
This guide is based on my installation of tTorrentLite on my emulated android RemixOS platform, connected to DuckieTV on my **Windows 7** platform, but it should hold true across other platforms (more or less).

### Pre requisites:
tTorrentLite **1.5.12** *or newer*. [Get the latest version at the Android Play store](https://play.google.com/store/apps/details?id=hu.tagsoft.ttorrent.lite)     
**OR**      
tTorrent Pro **1.5.12** *or newer*. [Get the latest version at the Android Play store](https://play.google.com/store/apps/details?id=hu.tagsoft.ttorrent.noads)      

DuckieTV **1.1.6** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)

Once you have installed **tTorrentLite** or **tTorrent Pro**, you will need to    

### set up the *tTorrent* WEBUI

  
Once the program is running, you need to start up **DuckieTV** and
### configure the DuckieTV tTorrent Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![]()

- And then click on the **Torrent** button    
![]()

- Now click on the **tTorrent** button    
![]()

- Next, click on the **tTorrent Integration** button    
![]()

- Enter the same **Username** and **Password** that you used on the tTorrent **Web Interface** settings page    
![]()

- if you are running tTorrent on a different computer than DuckieTV then enter its IP address in the **Address** box    
![]()

- Now click on the **Test and Save** button    
![]()

- You are connected!    
![]()

If all went well, you should see a green dot next the the **DuckieTV tTorrent Icon** on the left hand side and a **Status: Connected to tTorrent API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *Token* on the DuckieTV tTorrent Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *Token* (or any other fields), so when you try again, you will need to enter both the new *Token* (and any other fields you previously changed) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV tTorrent icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **tTorrent** and **DuckieTV** and starting them up again. Then click on the **DuckieTV tTorrent icon** to try establishing a connection.
- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
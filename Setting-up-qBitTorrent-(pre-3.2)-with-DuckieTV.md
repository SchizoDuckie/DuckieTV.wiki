****
Beginning with DuckieTV nightly-202412031757 the pre3.2 and 3.2+ versions are obsolete, only qBitTorrent 4.1 and newer is supported.
The rest of this document is obsolete.
****
This is a step by step guide on how to set up **qBitTorrent (pre 3.2)** with DuckieTV.
If you have a version of qBitTorrent at 3.2 or newer, see the [Setting up qBitTorrent 3.2 with DuckieTV](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-qBitTorrent-3.2-with-DuckieTV) guide.
This guide is based on my installation on a **Windows 7** platform, but this guide should hold true across the other platforms (more or less).

### Pre requisites:
qBitTorrent **prior to version 3.2**.

~~DuckieTV **1.1.4** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     


### Documents
The wiki for qBt can be found at https://github.com/qbittorrent/qBittorrent/wiki     
***
Once you have installed and started **qBitTorrent** we can 
### access the Web UI configuration page.
- Click on the **Tools** menu, and select the **Options** entry    
![](http://i.imgur.com/zF9zQgK.png)

- Click on the **Web UI Icon**    
![](http://i.imgur.com/mGuwMhd.png)

- Enable the Web UI Interface by clicking the **check-box** and enter a **Username** and **Password**    
![](http://i.imgur.com/YyFnDtW.png)

- Click the **Apply** and **OK** buttons    
![](http://i.imgur.com/5yeOAQD.png)

Start up **DuckieTV** and
### configure the DuckieTV qBitTorrent Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/dDqDlyX.png)

- Click on the **Torrent** button    
![](http://i.imgur.com/ro7I1J0.png)

- Click on the **qBitTorrent (pre 3.2)** button    
![](http://i.imgur.com/vxdulQm.png)

- Click on the **qBitTorrent (pre 3.2) integration** button    
![](http://i.imgur.com/kh65Gb1.png)

- Enter the same **username** and **password** that you used on qBitTorrent    
![](http://i.imgur.com/yVMURmk.png)

- if you are running qBitTorrent on a different computer than DuckieTV then enter its ip address in the **Address** box    
![](http://i.imgur.com/0C0pWfM.png)

- Click on the **Test and Save** button    
![](http://i.imgur.com/JKw2WTN.png)

- You are connected!    
![](http://i.imgur.com/lLtf8Qe.png)

If all went well, you should see a green dot next to the qBitTorrent Icon on the left hand side and a **Status: Connected to qBitTorrent (pre 3.2) API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *username* or *password* on the DuckieTV qBitTorrent Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you changed previously) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the DuckieTV **qBitTorrent icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **qBitTorrent** and **DuckieTV** and starting them up again. Then click on the **DuckieTV qBitTorrent icon** to try establishing a connection.
- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
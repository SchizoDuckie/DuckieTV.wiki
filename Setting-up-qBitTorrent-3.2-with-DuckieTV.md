This is a step by step guide on how to set up **qBitTorrent 3.2+** with DuckieTV.
If you are using a version of qBitTorrent prior to 3.2, then see the [Setting up qBitTorrent (pre 3.2) with DuckieTV](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-qBitTorrent-(pre-3.2)-with-DuckieTV) guide.
This guide is based on my installation on a **Windows 7** platform, but this guide should hold true across the other platforms (more or less).

# ALERT
**qBitTorrent** *3.3.13* **introduced Cross-Site Request Forgery protection for their WEBUI API. However, they set the rules too tight, and ended up denying any WEBUI API user except their own internal one.**    
**Issue [qbittorrent/qBittorrent#6882](https://github.com/qbittorrent/qBittorrent/issues/6882) was raised, and it appears that the next release** *3.3.14* **will loosen the rules enough to allow other clients access.**    
**Until then, if you want to use qBitTorrent with DuckieTV you will need to use version** *3.3.12* **.**     
![](http://i.imgur.com/G5EOTeN.png)*Windows* **x32** https://sourceforge.net/projects/qbittorrent/files/qbittorrent-win32/qbittorrent-3.3.12/qbittorrent_3.3.12_setup.exe/download     
![](http://i.imgur.com/G5EOTeN.png)*Windows* **x64** https://sourceforge.net/projects/qbittorrent/files/qbittorrent-win32/qbittorrent-3.3.12/qbittorrent_3.3.12_x64_setup.exe/download     
![](http://i.imgur.com/mntPFcL.png)*Mac* **OSX** https://sourceforge.net/projects/qbittorrent/files/qbittorrent-mac/qbittorrent-3.3.12/qbittorrent-3.3.12.dmg/download    
![](http://i.imgur.com/Tm3GZN1.png)*Linux* **Source TarBall** https://sourceforge.net/projects/qbittorrent/files/qbittorrent/qbittorrent-3.3.12/qbittorrent-3.3.12.tar.xz/download    
![](http://i.imgur.com/Tm3GZN1.png)*Linux* **Source TarBall** https://sourceforge.net/projects/qbittorrent/files/qbittorrent/qbittorrent-3.3.12/qbittorrent-3.3.12.tar.gz/download        
***

### Pre requisites:
qBitTorrent **3.2.1** *or newer*. ~~[Get the latest version at the official download site here](http://www.qbittorrent.org/download.php)~~

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed and started **qBitTorrent**, we can   
### access the Web Ui configuration page.
- Click on the **Tools** menu, and select the **Options** entry    
![](http://i.imgur.com/bXbWH7l.png)

- Click on the **Web UI Icon**    
![](http://i.imgur.com/cY4IVZf.png)

- Enable the Web UI Interface by clicking the **check-box** and enter a **Username** and **Password**    
![](http://i.imgur.com/c6YkD5J.png)

- Click the **Apply** and **OK** buttons    
![](http://i.imgur.com/yX22iRc.png)

Start up **DuckieTV** and
### configure the DuckieTV qBitTorrent 3.2+ Integration.
- Start up **DuckieTV** and click on the **Settings** Icon    
![](http://i.imgur.com/lG4WvSW.png)

- Click on the **Torrent** button    
![](http://i.imgur.com/Geku4Kp.png)

- Click on the **qBitTorrent 3.2+** button    
![](http://i.imgur.com/EckJHuQ.png)

- Click the **Reload DuckieTV to use qBitTorrent 3.2+** button    
**_Note: as of DuckieTV version 1.1.4 this is no longer neccessary_**    
![](http://i.imgur.com/e44eRHu.png)

- Click on the **qBitTorrent 3.2+ integration** button    
![](http://i.imgur.com/ADclTtD.png)

- Enter the same **username** and **password** that you used on qBitTorrent    
![](http://i.imgur.com/c3EfZaK.png)

- if you are running qBitTorrent on a different computer than DuckieTV then enter its ip address in the **Address** box    
![](http://i.imgur.com/u8iuDcr.png)

- Click on the **Test and Save** button    
![](http://i.imgur.com/EOVM94B.png)

- You are connected!    
![](http://i.imgur.com/6ZOkZGK.png)

If all went well, you should see a green dot next to the **DuckieTV qBitTorrent Icon** on the left hand side and a **Status: Connected to qBitTorrent 3.2+ API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *username* or *password* on the DuckieTV qBitTorrent 3.2+ Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any of the other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you changed previously) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV qBitTorrent 3.2+ icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **qBitTorrent 3.2+** and **DuckieTV** and starting them up again. Then click on the **DuckieTV qBitTorrent 3.2+ icon** to try establishing a connection.
- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
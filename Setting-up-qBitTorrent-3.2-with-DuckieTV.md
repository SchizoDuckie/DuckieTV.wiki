****
Beginning with DuckieTV nightly-202412031757 the pre3.2 and 3.2+ versions are obsolete, only qBitTorrent 4.1 and newer is supported.
The rest of this document is obsolete.
****
This is a step by step guide on how to set up **qBitTorrent 3.2+** with DuckieTV.
If you are using a version of qBitTorrent prior to 3.2, then see the [Setting up qBitTorrent (pre 3.2) with DuckieTV](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-qBitTorrent-(pre-3.2)-with-DuckieTV) guide.
This guide is based on my installation on a **Windows 7** platform, but this guide should hold true across the other platforms (more or less).

### Pre requisites:
qBitTorrent **3.3.14** *or newer*. [Get the latest version at the official download site here](http://www.qbittorrent.org/download.php)

~~DuckieTV **1.1.5** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     

***
# ALERT
5th December 2019     
qBt 4.2+ has a new WEBUI API that is not compatible with the Dtv 1.1.5 client interface (or a Dtv Nightly prior to 5th Dec 2019).     
To connect to qBt 4.2+ you will need a Dtv Nightly from [here](https://github.com/DuckieTV/Nightlies/releases)     
You also need to refresh your password on the qBt app WEB UI settings page. They have changed the way qBt encrypts the stored password and you need to save it again. Restart both qBt and Dtv afterwards.    
***
### Documents
The wiki for qBt can be found at https://github.com/qbittorrent/qBittorrent/wiki      
***
Once you have installed and started **qBitTorrent**, we can   
### access the Web UI configuration page.
- Click on the **Tools** menu, and select the **Options** entry    
![](http://i.imgur.com/bXbWH7l.png)

- Click on the **Web UI Icon**    
![](http://i.imgur.com/cY4IVZf.png)

- Enable the Web UI Interface by clicking the **check-box** and enter a **Username** and **Password**    
![](http://i.imgur.com/c6YkD5J.png)
***
### Note1:
  - if you are using qBt **4.1 or newer** then you need to un-check the **Enable Cross-Site Request Forgery (CSRF) protection** checkbox   
![](https://i.imgur.com/GVA5igo.png)
### Note2:
  - HTTPS connections are currently not supported.
***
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

- Click on the **qBitTorrent 3.2+ integration** button    
![](http://i.imgur.com/ADclTtD.png)

- Enter the same **username** and **password** that you used on qBitTorrent    
![](http://i.imgur.com/c3EfZaK.png)

- if you are running qBitTorrent on a different computer than DuckieTV then enter its ip address in the **Address** box    
![](http://i.imgur.com/u8iuDcr.png)

- Click on the **Test and Save** button    
![](http://i.imgur.com/EOVM94B.png)

- You are connected!     
**Note:** connecting to qBt 4.2+ can take Dtv longer than earlier releases. When waiting for the **Test and Save** results, please allow up to 30 seconds before looking for problems if it has not connected. You may see a not-connected error right at the start but it usually should clear within 30 seconds. 

![](http://i.imgur.com/6ZOkZGK.png)

If all went well, you should see a green dot next to the **DuckieTV qBitTorrent Icon** on the left hand side     
and a **Status: Connected to qBitTorrent 3.2+ API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.    

### Problems?
- Did you wait long enough for the connection to be established before closing the Integration panel?     
  For users of qBt **4.2 or newer**, it can take up to 30 seconds for the connection to be established, and the first connect attempt will always fail when Dtv tries to figure out which version of qBt its talking to.     
  But if it has not connected after 30 seconds then you have a genuine problem, so read on.     
- Did you get the *username* or *password* on the DuckieTV qBitTorrent 3.2+ Integration panel wrong?     
  When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any of the other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you changed previously) again.
- If you are using qBt **4.1 or newer**, did you remember to un-check the **enable Cross-Site Request Forgery Protection** check-box on the qBt app, Options, WEB UI configuration panel?
![](https://i.imgur.com/GVA5igo.png)
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV qBitTorrent 3.2+ icon** on the left. This will retry the connection attempt.
- If after 30 seconds the connection is still not established, try closing both **qBitTorrent 3.2+** and **DuckieTV** and starting them up again. Then wait and look at the **DuckieTV qBitTorrent 3.2+ icon**. Within. 30 seconds the Icon's **Red** dot should change to **Orange** and then **Green** when the connection is completed. Red and Orange may cycle a couple times during this period.
- Did you recently upgrade qBt to a new version?     
  Sometime the new releases require you to re-enter and save the apps' webui password, as the new version changes the encryption method. So save the qBt apps' webui password one more time, exit and restart the qBt app, start Dtv and try again.
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound qBt port? Do you need to add a permission rule?
- Still not connected? See if you can connect and login to the qBitTorrent 3.2+ WEBUI directly via your Browser. for example, 
at the address box paste `http://localhost:8080` and press enter.
![](https://i.imgur.com/8yom0aa.png)
  You should get the Login challenge followed by the qBitTorrent 3.2+ torrent page if successful.
![](https://i.imgur.com/9eiXBqO.png)
  If this does not work then you know the problem is with your qBitTorrent 3.2+ setup or with some system setup, such as firewall or antivirus or network or something.
- If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
- If you are running an alternate WebUI theme, turn it off. It may be interfering. DTV's qBt integration is dependant on either APIv1 or APIv2 using the standard qBt WEBUI interface. If the alternative WebUI you are using differs in any way from the standard command paths or results structures, then DTV will not be able to talk to it.
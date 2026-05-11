This is a step by step guide on how to set up **qBitTorrent** versions 4.1 to 5.1 with DuckieTV.     
If you are using qBitTorrent 5.2 and newer then read https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-qBitTorrent52plus-with-DuckieTV.     
If you are using a version of qBitTorrent prior to 4.1, then you are out of luck, DuckieTV starting with nightly-202412031757 no longer supports these old versions.     
This guide is based on my installation on a **Windows 7** platform, but this guide should hold true across the other platforms (more or less).

### Pre requisites:
qBitTorrent **4.1** to **5.1**.

Dtv **nightly-202603251838**. [Get it from the official download site here](https://github.com/DuckieTV/Nightlies/releases/tag/nightly-202603251838)     

***

### Documents
The wiki for qBt can be found at https://github.com/qbittorrent/qBittorrent/wiki      
***

## Note: While the pictures are from the 3.2 versions, they still apply to the 4.1+ so I have not bothered to update them. Just treat any references in the pictures for 3.2 as 4.1 ;-)

Once you have installed and started **qBitTorrent**, we can   
### access the Web UI configuration page.
- Click on the **Tools** menu, and select the **Options** entry    
![](http://i.imgur.com/bXbWH7l.png)

- Click on the **Web UI Icon**    
![](http://i.imgur.com/cY4IVZf.png)

- Enable the Web UI Interface by clicking the **check-box** and enter a **Username** and **Password**    
![](http://i.imgur.com/c6YkD5J.png)

- Un-check the **Enable Cross-Site Request Forgery (CSRF) protection** checkbox   
![](https://i.imgur.com/GVA5igo.png)

- HTTPS connections are currently not supported.

- Click the **Apply** and **OK** buttons    
![](http://i.imgur.com/yX22iRc.png)

Start up **DuckieTV** and
### configure the DuckieTV qBitTorrent 4.1+ Integration.
- Start up **DuckieTV** and click on the **Settings** Icon    
![](http://i.imgur.com/lG4WvSW.png)

- Click on the **Torrent** button    
![](http://i.imgur.com/Geku4Kp.png)

- Click on the **qBitTorrent 4.1+** button    
![](http://i.imgur.com/EckJHuQ.png)

- Click on the **qBitTorrent 4.1+ integration** button    
![](http://i.imgur.com/ADclTtD.png)

- Enter the same **username** and **password** that you used on qBitTorrent    
![](http://i.imgur.com/c3EfZaK.png)

- if you are running qBitTorrent on a different computer than DuckieTV then enter its ip address in the **Address** box    
![](http://i.imgur.com/u8iuDcr.png)

- Click on the **Test and Save** button    
![](http://i.imgur.com/EOVM94B.png)

- You are connected!     
![](http://i.imgur.com/6ZOkZGK.png)

If all went well, you should see a green dot next to the **DuckieTV qBitTorrent Icon** on the left hand side     
and a **Status: Connected to qBitTorrent 4.1+ API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.    

### Gotcha
DuckieTV polls qBitTorrent every 3 seconds to fetch the download status. If you are using qBt Seeding Limit option to remove the torrent, then do not set the trigger too low, or you may end up removing the torrent from qBt before Dtv has had a chance to see the download reach 100%. If Dtv thinks the torrent has vanished it will flag the download as lost and not mark the episode as downloaded.    

### Problems?
- Did you get the *username* or *password* on the DuckieTV qBitTorrent 4.1+ Integration panel wrong?     
  When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any of the other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you changed previously) again.
- did you remember to un-check the **enable Cross-Site Request Forgery Protection** check-box on the qBt app, Options, WEB UI configuration panel?
![](https://i.imgur.com/GVA5igo.png)
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV qBitTorrent 4.1+ icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **qBitTorrent 4.1+** and **DuckieTV** and starting them up again. Then wait and look at the **DuckieTV qBitTorrent 4.1+ icon**. The Icon's **Red** dot should change to **Orange** and then **Green** when the connection is completed.   
- Did you recently upgrade qBt to a new version?     
  Sometime the new releases require you to re-enter and save the apps' webui password, as the new version may change the encryption method. So save the qBt apps' webui password one more time, exit and restart the qBt app, start Dtv and try again.
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound qBt port? Do you need to add a permission rule?
- Still not connected? See if you can connect and login to the qBitTorrent 4.1+ WEBUI directly via your Browser. for example, 
at the address box paste `http://localhost:8080` and press enter.
![](https://i.imgur.com/8yom0aa.png)
  You should get the Login challenge followed by the qBitTorrent 4.1+ torrent page if successful.
![](https://i.imgur.com/9eiXBqO.png)
  If this does not work then you know the problem is with your qBitTorrent 4.1+ setup or with some system setup, such as firewall or antivirus or network or something.
- If you are running an alternate WebUI theme, turn it off. It may be interfering. DTV's qBt integration is dependant on APIv2 using the standard qBt WEBUI interface. If the alternative WebUI differs in any way from the standard command paths or results structures, then DTV will not be able to talk to it.
- Check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
- if the Dtv log shows that qBt is returning 403, then this means that you have exceeded the qBt failed attempts limit, and qBt is now banning access for a period of time. The settings for the limit on the number of attempts and how long the ban will last are in the qBt WEBUI settings. (the default limit is 5, with a ban period of 3600 seconds). And if you look at the qBt log you should find the ban record with the reason for the ban.     
- if you cannot resolve then feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)

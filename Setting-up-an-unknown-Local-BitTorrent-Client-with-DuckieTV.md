So you are using a BitTorrent client (maybe a Streaming player, or a Web Torrent running on your browser, or some other torrent client that does not have an API/WEBUI interface) on the same computer as DuckieTV.
Can you get Dtv to pass torrents to this local client?

Possibly. As long as that local client is set up as the OS default magnet/.torrent client, then it should be possible for  Dtv to submit magnets and .torrents to the OS and let the OS initiate the default client to handle the request.

However, the caveat is that Dtv will not be able to track the progress of the torrent download, and will just set the episode as downloaded the moment the magnet/.torrent is passed to the OS.
 
### Pre requisites:

DuckieTV **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases)

***
Once you have installed your local BitTorrent client and made it the default program for magnets and .torrents in your OS settings

Then

Start up **DuckieTV** and
### configure DuckieTV for use without any Client Integration (None).
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/5B2fHdg.png)

- And then click on the **Torrent** button    
![](http://i.imgur.com/LIkKVmr.png)

- Now click on the **Vuze** button    
![](http://i.imgur.com/IOhYrOW.png)

- Next, click on the **Vuze Integration** button    
![](http://i.imgur.com/ms68ifc.png)

- Enter the same **Username** and **Password** that you used on the Vuze **HTML Web UI** settings page    
![](http://i.imgur.com/aZGLmKZ.png)

- if you are running Vuze on a different computer than DuckieTV then enter its ip address in the **Address** box    
![](http://i.imgur.com/ahxh4kG.png)

- Now click on the **Test and Save** button    
![](http://i.imgur.com/WoedMyS.png)

- You are connected!    
![](http://i.imgur.com/ynnZB5D.png)

If all went well, you should see a green dot next the the **DuckieTV Vuze Icon** on the left hand side and a **Status: Connected to Vuze API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- So it's not working. That's too bad. Dtv submits the magnet or .torrent to your OS. Any problems are outside of DTv's control. :-b
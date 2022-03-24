This is a step by step guide on how to set-up **tTorrent** with DuckieTV.     
This guide is based on my installation of **tTorrentLite** on my *emulated android RemixOS* platform, connected to DuckieTV on my **Windows 7** platform, but it should hold true across other platforms (more or less).

### Pre requisites:
tTorrentLite **1.5.12** *or newer*. [Get the latest version at the Android Play store](https://play.google.com/store/apps/details?id=hu.tagsoft.ttorrent.lite)     
**OR**      
tTorrent Pro **1.5.12** *or newer*. [Get the latest version at the Android Play store](https://play.google.com/store/apps/details?id=hu.tagsoft.ttorrent.noads)      

~~DuckieTV **1.1.6** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     

Once you have installed **tTorrentLite** or **tTorrent Pro**, you will need to    

### set up the *tTorrent* WEBUI
- Start up tTorrent and click on the **Options** Icon    
![](https://i.imgur.com/UkIDsm9.png)

- Then click on the *Setting* menu    
![](https://i.imgur.com/6TX0aZy.png)

- And then click on the *Web Interface* menu     
![](https://i.imgur.com/1y2jwqx.png)

- Next, toggle the *Web Interface* switch **on**, and do the same to the *Authentication* switch    
![](https://i.imgur.com/dVJKavL.png)
***
### Note:
- SSL is currently not supported.
***
- Now enter the *Username* and *Password* for your *web Interface* security login.    
![](https://i.imgur.com/cvGkg47.png)

- and use the *back* arrow to return to the main tTorrent page.    
  
Once the program is configured, you need to start up **DuckieTV** and
### configure the DuckieTV tTorrent Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](https://i.imgur.com/tCOnQ67.png)

- And then click on the **Torrent** button    
![](https://i.imgur.com/Frq9HIe.png)

- Now click on the **tTorrent** button    
![](https://i.imgur.com/kcj9z4L.png)

- Next, click on the **tTorrent Integration** button    
![](https://i.imgur.com/hD8ydlA.png)

- Enter the same **Username** and **Password** that you used on the tTorrent **Web Interface** settings page    
![](https://i.imgur.com/P08dEj4.png)

- if you are running tTorrent on a different computer than DuckieTV then enter its IP address in the **Address** box    
![](https://i.imgur.com/ffiWi9L.png)

- Now click on the **Test and Save** button    
![](https://i.imgur.com/U4LjiOu.png)

- You are connected!    
![](https://i.imgur.com/7EF8Rf5.png)

If all went well, you should see a green dot next the the **DuckieTV tTorrent Icon** on the left hand side and a **Status: Connected to tTorrent API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *Username* or *Password* on the DuckieTV tTorrent Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *Username* or *Password* (or any other fields), so when you try again, you will need to enter both the new *Username* and *Password* (and any other fields you previously changed) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV tTorrent icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **tTorrent** and **DuckieTV** and starting them up again. Then click on the **DuckieTV tTorrent icon** to try establishing a connection.
- In the unlikely situation where you may be running multiple torrent clients on the same PC as DuckieTV, especially either BiglyBT or Vuze alongside Transmission, ensure you allocate unique WEBUI ports on each of the clients.
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound qBt port? Do you need to add a permission rule?
- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
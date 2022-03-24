This is a step by step guide on how to set up **&micro;Torrent Classic via its WebUI** with **DuckieTV**.
This guide is based on my installation on a **Windows 7** platform of **&micro;Torrent Classic**, but this guide should hold true across the other platforms (more or less).

### Pre requisites:
&micro;Torrent Classic **2.2.1** *or newer*. [Get the latest version at the official download site here](https://www.utorrent.com/)     
Note: this is **not** WEB &micro;Torrent, which is a different product.      

~~DuckieTV **1.1.4** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     


### Documents
Support for uTorrent Classic can be found at http://help.utorrent.com/     
***
Once you have installed and started **&micro;Torrent Classic**, we can    

### access the Web UI configuration page.
- Click on the **Options** menu entry and select **Preferences**    
![](http://i.imgur.com/nwYP02z.png)

- Now click on **Advanced** to expand the list    
![](http://i.imgur.com/Rn9nUqG.png)

- And then click on **Web UI** to bring up its configuration panel    
![](http://i.imgur.com/BZfxEfw.png)

- Click on the **Enable Web UI** check box and then enter a **Username** and **Password**    
![](http://i.imgur.com/gTUgKlV.png)

- Next, enable the **Alternative Listening Port** by clicking on the check box, and set the port to **8080** if it is not this already.    
![](http://i.imgur.com/oJZnw4I.png)

- Now click on the **Apply** and **OK** buttons to save your settings.    
![](http://i.imgur.com/WgSib2k.png)

Start up **DuckieTV** and
### configure the DuckieTV &micro;Torrent Web UI Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/ZXPP0KA.png)

- And then click on the **Torrent** button    
![](http://i.imgur.com/atobidY.png)

- Now click on the **&micro;Torrent Web UI** button    
![](http://i.imgur.com/fEQ76G3.png)

- Next, click on the **&micro;Torrent Web UI Integration** button    
![](http://i.imgur.com/KF5hOyk.png)

- Enter the same **Username** and **Password** that you used on the &micro;Torrent **Web UI** settings page    
![](http://i.imgur.com/btVLfU6.png)

- if you are running &micro;Torrent on a different computer than DuckieTV then enter its ip address in the **Address** box    
![](http://i.imgur.com/2OyMlcW.png)

- And press the **Test and Save** button    
![](http://i.imgur.com/RbUn7Ty.png)

- you are connected!    
![](http://i.imgur.com/O6HAJ1d.png)
If all went well, you should see a green dot next to the **&micro;Torrent Web UI Icon** on the left hand side and a **Status: Connected to &micro;Torrent WebUI API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *username* or *password* on the DuckieTV &micro;Torrent Web UI Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you previously changed) again.
- If you are running &micro;Torrent on the same computer as DuckieTV and you are using `localhost` as the IP address, then try switching to `127.0.0.1` instead. Some systems cannot resolve localhost, and 127.0.0.1 is the same end address.     
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV &micro;Torrent Web UI icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **&micro;Torrent** and **DuckieTV**. To shut down &micro;Torrent properly, **do not use the Window Close X** button, (circled in yellow in the image below), but use the **File** menu and select **Exit**. 
![](http://i.imgur.com/3aMVS5f.png)
  After starting them up again, click on the **DuckieTV &micro;Torrent Web UI icon** to try establishing a connection.
- Still not connected? See if you can connect and login to the &micro;Torrent WEBUI directly via your Browser. for example, 
at the address box paste `http://localhost:8080\gui` and press enter.
![](https://i.imgur.com/eglFe4L.png)
  You should get the Login challenge followed by the &micro;Torrent torrent page if successful.
![](https://i.imgur.com/puNQ3mb.png)
  If this does not work then you know the problem is with your &micro;Torrent setup or with some system setup, such as firewall or antivirus or network or something.
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound qBt port? Do you need to add a permission rule?
- If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
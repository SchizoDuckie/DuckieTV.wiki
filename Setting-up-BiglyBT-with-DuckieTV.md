****
this page is out of date. new BiglyBT version 3.9.0.0 has a different method and this page will be updated as soon as I find time.
****
This is a step by step guide on how to set-up **BiglyBT** with DuckieTV.     
This guide is based on my installation on the **Windows 7** platform, but it should hold true across other platforms (more or less).

### Pre requisites:
BiglyBT **1.0.x.x** *or newer*. [Get the latest version at the official download site here](https://www.biglybt.com/)

~~DuckieTV **1.1.5** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     


### Documents
At this early stage in BiglyBT's development, it is very much a clone of Vuze until it branches away. So the Vuze user guide at http://wiki.vuze.com/w/User_Guide is a good place for information.
***
Once you have installed **BiglyBT**, you next need to    

### access the BiglyBT Web Remote settings page.
- Click on the **Tools** menu and select the **Options** entry    
![](https://i.imgur.com/igWvung.png)

- Click on the **Arrow** next to the **Plugins** option to expand the list    
![](https://i.imgur.com/S8Tdpp5.png)

- And scroll down to the **BiglyBT Web Remote** and click on that entry    
![](https://i.imgur.com/IAwjwMJ.png)

- Click the **Enable** check box to activate the plugin    
![](https://i.imgur.com/7xQ0QqD.png)
***
### Note:
- HTTPS is currently not supported.
***
- then Scroll down and click on the **Enable Password** check box, and enter a **Username** and **Password**    
![](https://i.imgur.com/1Pn6Kpm.png)

- Click on the **Save** button    
![](https://i.imgur.com/Ne36lir.png)

Start up **DuckieTV** and
### configure the DuckieTV BiglyBT Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/LN4Rsif.png)

- And then click on the **Torrent** button    
![](http://i.imgur.com/HM2Exms.png)

- Now click on the **BiglyBT** button    
![](http://i.imgur.com/ZR0PcZB.png)

- Next, click on the **BiglyBT Integration** button    
![](http://i.imgur.com/OA5cI7E.png)

- Enter the same **Username** and **Password** that you used on the **BiglyBT Web Remote** settings page    
![](http://i.imgur.com/hh4dyzP.png)

- if you are running BiglyBT on a different computer than DuckieTV then enter its IP address in the **Address** box    
![](http://i.imgur.com/9MmwKRa.png)

- Now click on the **Test and Save** button    
![](http://i.imgur.com/ZEcCwqG.png)

- You are connected!    
![](http://i.imgur.com/lQQaWSy.png)

If all went well, you should see a green dot next the the **DuckieTV BiglyBT Icon** on the left hand side and a **Status: Connected to BiglyBT API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *username* or *password* on the DuckieTV BiglyBT Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you previously changed) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV BiglyBT icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **BiglyBT** and **DuckieTV** and starting them up again. Then click on the **DuckieTV BiglyBT icon** to try establishing a connection.
- Still not connected? See if you can connect and login to the BiglyBT WEBUI directly via your Browser. for example, 
at the address box paste `http://localhost:9091` and press enter.
![](https://i.imgur.com/0vKJhKh.png)
  You should get the Login challenge followed by the BiglyBT torrent page if successful.
![](https://i.imgur.com/URYae68.png)
  If this does not work then you know the problem is with your BiglyBT setup or with some system setup, such as firewall or antivirus or network or something.
- In the unlikely situation where you may be running multiple torrent clients on the same PC as DuckieTV, especially either Transmission or Vuze alongside BiglyBT, ensure you allocate unique WEBUI ports on each of the clients.
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound BiglyBT port? Do you need to add a permission rule?
- Also double check that the BiglyBT **WEB Remote** setting for **Access Control Mode** is set to **full** and not *view*.
- Check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
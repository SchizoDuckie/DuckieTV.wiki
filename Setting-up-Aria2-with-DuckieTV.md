![](https://i.imgur.com/0tvePNZ.png)
***
# ALERT
this page is cloned from the BiglyBT wiki page, and links and images have yet to be converted
***
This is a step by step guide on how to set-up **Aria2** with DuckieTV.     
This guide is based on my installation on the **Windows 7** platform, but it should hold true across other platforms (more or less).

### Pre requisites:
Aria2 **1.0.x.x** *or newer*. [Get the latest version at the official download site here](https://www.biglybt.com/)

DuckieTV **1.1.5** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **Aria2**, you next need to    

### access the Aria2 Web Remote settings page.
- Click on the **Tools** menu and select the **Options** entry    
![](http://i.imgur.com/2N7DQph.png)

- Click on the **Arrow** next to the **Plugins** option to expand the list    
![](http://i.imgur.com/mJjRDOU.png)

- And scroll down to the **Aria2 Web Remote** and click on that entry    
![](http://i.imgur.com/vDqrK3A.png)

- Click the **Enable** check box to activate the plugin    
![](http://i.imgur.com/2JiH8pZ.png)

- then Scroll down and click on the **Enable Password** check box, and enter a **Username** and **Password**    
![](http://i.imgur.com/R64GULB.png)

- Click on the **Save** button    
![](http://i.imgur.com/DTlMjYK.png)

Start up **DuckieTV** and
### configure the DuckieTV Aria2 Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/LN4Rsif.png)

- And then click on the **Torrent** button    
![](http://i.imgur.com/HM2Exms.png)

- Now click on the **Aria2** button    
![](http://i.imgur.com/ZR0PcZB.png)

- Next, click on the **Aria2 Integration** button    
![](http://i.imgur.com/OA5cI7E.png)

- Enter the same **Username** and **Password** that you used on the **Aria2 Web Remote** settings page    
![](http://i.imgur.com/hh4dyzP.png)

- if you are running Aria2 on a different computer than DuckieTV then enter its IP address in the **Address** box    
![](http://i.imgur.com/9MmwKRa.png)

- Now click on the **Test and Save** button    
![](http://i.imgur.com/ZEcCwqG.png)

- You are connected!    
![](http://i.imgur.com/lQQaWSy.png)

If all went well, you should see a green dot next the the **DuckieTV Aria2 Icon** on the left hand side and a **Status: Connected to Aria2 API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *username* or *password* on the DuckieTV Aria2 Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you previously changed) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Aria2 icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Aria2** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Aria2 icon** to try establishing a connection.
- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
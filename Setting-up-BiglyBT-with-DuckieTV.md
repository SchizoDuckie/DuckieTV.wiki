![](http://i.imgur.com/0tvePNZ.png)
# Alert
Since **BiglyBT** is based on a fork of **Vuze**, the setup is, at this early stage of BiglyBT's life, pretty much identical to that of Vuze.    
So as you follow this guide, just mentally swap out mention of *Vuze* and replace it with *BiglyBT* and you should not have any problems. I will get around to replacing all the images with BiglyBT specific ones in the near future. 
***
This is a step by step guide on how to set-up **BiglyBT Bittorrent** with DuckieTV.
This guide is based on my installation on the **Windows 7** platform, but this guide should hold true across other platforms (more or less).

### Pre requisites:
BiglyBT **1.0.x.x** *or newer*. [Get the latest version at the official download site here](https://www.biglybt.com/)

DuckieTV **1.1.5** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **BiglyBT**, you next need to    

### access the BiglyBT Web Remote settings page.
- Click on the **Tools** menu and select the **Options** entry    
![](http://i.imgur.com/4wNbZeQ.png)

- Click on the **Arrow** next to the **Plugins** option to expand the list    
![](http://i.imgur.com/3UWJgAD.png)

- And scroll down to the **BiglyBT Web Remote** and click on that entry    
![](http://i.imgur.com/pEoCNcj.png)

- Click the **Enable** check box to activate the plugin    
![](http://i.imgur.com/7yVleI0.png)

- then Scroll down and click on the **Enable Password** check box, and enter a **Username** and **Password**    
![](http://i.imgur.com/onbqZ7b.png)

- Click on the **Save** button    
![](http://i.imgur.com/YeGNLHj.png)

Start up **DuckieTV** and
### configure the DuckieTV BiglyBT Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/5B2fHdg.png)

- And then click on the **Torrent** button    
![](http://i.imgur.com/LIkKVmr.png)

- Now click on the **BiglyBT** button    
![](http://i.imgur.com/IOhYrOW.png)

- Next, click on the **BiglyBT Integration** button    
![](http://i.imgur.com/ms68ifc.png)

- Enter the same **Username** and **Password** that you used on the **BiglyBT Web Remote** settings page    
![](http://i.imgur.com/aZGLmKZ.png)

- if you are running BiglyBT on a different computer than DuckieTV then enter its ip address in the **Address** box    
![](http://i.imgur.com/ahxh4kG.png)

- Now click on the **Test and Save** button    
![](http://i.imgur.com/WoedMyS.png)

- You are connected!    
![](http://i.imgur.com/ynnZB5D.png)

If all went well, you should see a green dot next the the **DuckieTV BiglyBT Icon** on the left hand side and a **Status: Connected to BiglyBT API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *username* or *password* on the DuckieTV BiglyBT Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you previously changed) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV BiglyBT icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **BiglyBT** and **DuckieTV** and starting them up again. Then click on the **DuckieTV BiglyBT icon** to try establishing a connection.
- Still not connected? If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
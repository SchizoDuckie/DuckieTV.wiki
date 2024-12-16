This is a step by step guide on how to set-up **Vuze Bittorrent** with DuckieTV.
This guide is based on my installation on the **Windows 7** platform, but this guide should hold true across other platforms (more or less).

### Pre requisites:
Vuze Bittorrent **5.7.6.0** [Get the last version at the official download site here](https://www.vuze.com/)
#### Note: Maintenance and development of Vuze ground to a halt in early 2017, with no new releases or commits being made since April 2017. 

Vuze Web Remote **0.5.9** *or newer*. [Installed using the Vuze Plugin manager, described below.](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-Vuze-with-DuckieTV#access-the-vuze-plugin-manager) 

~~DuckieTV **1.1.4** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     

### Documents
The Vuze user guide can be found at http://wiki.vuze.com/w/User_Guide     
***
Once you have installed **Vuze Bittorrent** (I recommend using the *customize* option so you can choose to *decline* any of the additional *giftware*), you next need to install the **Vuze Web Remote** Plugin. So Start **Vuze**, and

### access the Vuze Plugin Manager.
- Click on the **Plugin** menu entry and select the **Installation Wizard**    
![](http://i.imgur.com/mVh98bB.png)

- Click on the **Next** button    
![](http://i.imgur.com/7tndSj3.png)

- Scroll down until you find the **Vuze Web Remote** entry, click its **check box** to select it, and then press the **Next** button    
![](http://i.imgur.com/aeiOwsx.png)

- Click on the **Install for All Users** radio button, then click the **Finish** button.    
![](http://i.imgur.com/hFIBvDW.png)

- Press the **Install** button to load the plugin.    
![](http://i.imgur.com/82PSlvX.png)

- And press the **Restart Vuze Now** button to complete the plugin integration.    
![](http://i.imgur.com/N1AR8xs.png)

Now we can
### access the Vuze Web Remote settings page.
- Click on the **Tools** menu and select the **Options** entry    
![](http://i.imgur.com/4wNbZeQ.png)

- Click on the **Arrow** next to the **Plugins** option to expand the list    
![](http://i.imgur.com/3UWJgAD.png)

- And scroll down to the **Vuze Web Remote** and click on that entry    
![](http://i.imgur.com/pEoCNcj.png)

- Click the **Enable** check box to activate the plugin    
![](http://i.imgur.com/7yVleI0.png)
***
### Note:
- HTTPS is currently not supported.
***
- then Scroll down and click on the **Enable Password** check box, and enter a **Username** and **Password**    
![](http://i.imgur.com/onbqZ7b.png)

- Click on the **Save** button    
![](http://i.imgur.com/YeGNLHj.png)

Start up **DuckieTV** and
### configure the DuckieTV Vuze Integration.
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
- Did you get the *username* or *password* on the DuckieTV Vuze Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you previously changed) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Vuze icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Vuze** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Vuze icon** to try establishing a connection.
- Still not connected? See if you can connect and login to the Vuze WEBUI directly via your Browser. for example, 
at the address box paste `http://localhost:9091` and press enter.
![](https://i.imgur.com/DWZhOtQ.png)
  You should get the Login challenge followed by the Vuze torrent page if successful.
![](https://i.imgur.com/7enq9Dh.png)
  If this does not work then you know the problem is with your Vuze setup or with some system setup, such as firewall or antivirus or network or something.
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound Vuze port? Do you need to add a permission rule?
- In the unlikely situation where you may be running multiple torrent clients on the same PC as DuckieTV, especially either Transmission or BiglyBT alongside Vuze, ensure you allocate unique WEBUI ports on each of the clients.
- Check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
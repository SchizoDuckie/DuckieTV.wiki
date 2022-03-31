This is a step by step guide on how to set-up **Tixati** with DuckieTV.
This guide is based on my installation on the **Windows 10** platform, but this guide should hold true across other platforms (more or less).

### Pre requisites:
Tixati **2.86** *or newer*. [Get the latest version at the official download site here](http://www.tixati.com/download/)

~~DuckieTV **1.1.4** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     


### Documents
Support for Tixati can be found at https://support.tixati.com/     
***
Once you have installed and started **Tixati**, we can    
### access the Web Interface settings page.

- Click on the **Settings Icon**    
![](http://i.imgur.com/7NNKfeR.png)

- Scroll down the **User Interface** list and click on the **Web Interface** entry     
![](http://i.imgur.com/VkcmADu.png)

- Select **On** from the pull down list on the **Activate Web Interface** option    
![](http://i.imgur.com/YbLDa3X.png)
***
### Note:
- HTTPS is currently not supported.
***
- Enter a **Username** and **Password** in the **Users input box**    
![Enter a Username and Password in the Users input box](http://i.imgur.com/yaQRacW.png)
Note the **/** separating the username and password, a requirement for this panel.    

- Now click on the **Close** button    
![](http://i.imgur.com/jboef4l.png)

Start up **DuckieTV** and
### configure the DuckieTV Tixati Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/sBuzbK6.png)

- And then click on the **Torrent** button    
![](http://i.imgur.com/0kxbujs.png)

- Now click on the **Tixati** button    
![](http://i.imgur.com/NVFCYSx.png)

- And then click on the **Tixati Integration** button    
![](http://i.imgur.com/kIs0Amm.png)

- Now enter the **Username** and **Password** that you previously set up on Tixati    
![](http://i.imgur.com/5jiyiSX.png)

- if you are running Tixati on a different computer than DuckieTV then enter its ip address in the **Tixati Address** box    
![](http://i.imgur.com/nkzufQ9.png)

- And click on the **Test and Save** button    
![](http://i.imgur.com/PLzHdvJ.png)

- You are connected!    
![](http://i.imgur.com/GeEEMJE.png)

If all went well, you should see a green dot next to the **DuckieTV Tixati Icon** on the left hand side and a **Status: Connected to Tixati API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.     

### Problems?
- Did you get the *username* or *password* on the DuckieTV Tixati Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password* (or any other fields), so when you try again, you will need to enter both the new *username* and *password* (and any other fields you previously changed) again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Tixati icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Tixati** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Tixati icon** to try establishing a connection.
- Still not connected? See if you can connect and login to the Tixati WEBUI directly via your Browser. for example, 
at the address box paste `http://localhost:8888` and press enter.
![](https://i.imgur.com/ePK5zJD.png)
  You should get the Login challenge followed by the Tixati torrent page if successful.
![](https://i.imgur.com/Wxj6Dus.png)
  If this does not work then you know the problem is with your Tixati setup or with some system setup, such as firewall or antivirus or network or something.
- Could your local firewall or security app or router be blocking Dtv from accessing the inbound/outbound qBt port? Do you need to add a permission rule?
- If you are using DuckieTV as a *Chrome Browser Extension*, or as a *Nightly Standalone*, then you can check the **DuckieTV console log** for errors, by pressing the **F12** key (on Windows and Linux) or **Cmd-Alt-I** (OSX) to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
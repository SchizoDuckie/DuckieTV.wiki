![](http://i.imgur.com/0tvePNZ.png)
This is a step by step guide on how to set up **Ktorrent** with DuckieTV.
This guide is based on my installation on a **Ubuntu 15** platform, but this guide should hold true across the other platforms (more or less).

###Pre requisites:###
Ktorrent **2.84** *or newer*. [Get the latest **Mac & Unix** version at the official download site here](http://www.Ktorrentbt.com/download/)

DuckieTV **1.1.4** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed and started **Ktorrent**, we can   

###enable the Web and Magnet plugins.###
- Click on the **Plugins** tool bar and enable all the plugins you wish to use. At the very minimum, make sure you enable the **Web Interface** and **Magnet Generator** plugins by clicking on their check boxes.
![](http://i.imgur.com/2Xvy78w.png)

- Next, click on the **Configure** tool bar and then click on the **Web Interface** icon to view its settings
![](http://i.imgur.com/1stSDks.png)

- Now tick the **Login required** check box, and enter a **Username** and **Password**. Then click on the **Apply** and **OK** buttons.
![](http://i.imgur.com/GyhpIf2.png)

Start up **DuckieTV** and
###configure the DuckieTV Ktorrent Integration.###
- Start up DuckieTV and click on the **Settings** Icon
![](http://i.imgur.com/8Twkzw6.png)

- And then click on the **Torrent** button
![](http://i.imgur.com/6cdR9hz.png)

- Now click on the **Ktorrent** button
![](http://i.imgur.com/VRrM4Yp.png)

- And then click on the **Reload DuckieTV to use Ktorrent** button   
**_Note: as of DuckieTV version 1.1.4 this is no longer neccessary_**    
![](http://i.imgur.com/2Y5FpX8.png)

- Next, click on the **Ktorrent Integration** button
![](http://i.imgur.com/k50zqPn.png)

- Enter the same **Username** and **Password** that you used on the Ktorrent **Remote Control** settings page
![](http://i.imgur.com/LNPsLsN.png)

- if you are running Ktorrent on a different computer than DuckieTV then enter its ip address in the **Address** box
![](http://i.imgur.com/A9r7oCt.png)

- And press the **Test and Save** button
![](http://i.imgur.com/hJYvrkX.png)

- you are connected!
![](http://i.imgur.com/Z9qv575.png)
If all went well, you should see a green dot next to the **Ktorrent Icon** on the left hand side.

###Problems?###
- Did you get the *username* or *password* on the DuckieTV Ktorrent Integration panel wrong? When you press the *Test and Save* button, and the test **fails**, DuckieTV **does not save** the *username* and *password*, so when you try again, you will need to enter both the new *username* and *password* again.
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Ktorrent icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Ktorrent** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Ktorrent icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
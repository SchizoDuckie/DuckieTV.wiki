This is a step by step guide on how to set-up **Deluge 1.3+** with DuckieTV.
This guide is based on my installation on the **Windows 7** platform, but this guide should hold true across other platforms (more or less).

###Pre requisites:###
Deluge **1.3.x** *or newer*. [Get the latest version at the official download site here](http://dev.deluge-torrent.org/wiki/Download)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **Deluge**, we need to 
###enable the Web UI plugin.###
- Click on **Edit** menu and select **Preferences** 
![Click on Edit menu and select Preferences](http://i.imgur.com/Ti9qDby.png)

- Scroll down the **Categories** list, and click on the **Plugins** entry
![Scroll down the Categories list, and click on the Plugins entry](http://i.imgur.com/76xfygu.png)

- Enable the **Web UI** plugin by clicking on its **check box**
![Enable the Web UI plugin by clicking on its check box](http://i.imgur.com/RVGU1hl.png)

Now we can 
###access the Web Ui configuration page.###

- Access the **Web UI** settings page by clicking on  the **Web UI** entry in the **Categories** list** **
![Access the Web UI settings page by clicking on the Web UI entry in the Categories list](http://i.imgur.com/eoV4kS4.png)

- Enable the **Web Interface** by clicking on its **check box**, then click on the **Apply** and **OK** buttons.** **
![Enable the Web Interface by clicking on its check box, then click on the Apply and OK buttons](http://i.imgur.com/9jbgVSx.png)

Start up **DuckieTV** and
###configure the DuckieTV Deluge Integration.###
- Start up DuckieTV and click on the **Settings** Icon
![Start up DuckieTV and click on the Settings Icon](http://i.imgur.com/FjQ4Ysu.png)

- And then click on the **Torrent** button
![And then click on the Torrent button](http://i.imgur.com/x0Pzq3r.png)

- Now click on the **Deluge** radio button
![Now click on the Deluge radio button](http://i.imgur.com/d3v4swS.png)

- And then click on the **Reload DuckieTV to use Deluge** button
![And then click on the Reload DuckieTV to use Deluge button](http://i.imgur.com/f75rbTZ.png)

- Next, click on the **Deluge Integration** button
![Next click on the Deluge Integration button](http://i.imgur.com/oKbsaH9.png)

- if you want the change the default Deluge **Web UI password**, read the **FAQ** [here](http://dev.deluge-torrent.org/wiki/Faq#WebUI1)

- Now click on the **Test and Save** button
![Now click on the Test and Save button](http://i.imgur.com/Lh61YqW.png)

- You are connected
![You are connected](http://i.imgur.com/CgotfYZ.png)

If all went well, you should see a green dot next the the **DuckieTV Deluge Icon** on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Deluge icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Deluge** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Deluge icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
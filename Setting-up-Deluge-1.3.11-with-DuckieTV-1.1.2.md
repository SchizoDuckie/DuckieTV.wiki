![Page under construction](http://i.imgur.com/0tvePNZ.png)

This is a step by step guide on how to set-up **Deluge 1.3+** with DuckieTV.
This guide is based on my installation on the **Windows 7** platform, but this guide should hold true across other platforms (more or less).

###Pre requisites:###
Deluge **1.3.x** *or newer*. [Get the latest version at the official download site here](http://dev.deluge-torrent.org/wiki/Download)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **Deluge**, we need to 
###access the Web Ui configuration page.###
- Click on  **something** 
![]()


Start up **DuckieTV** and
###configure the DuckieTV Deluge Integration.###
- Start up DuckieTV and click on the **Settings** Icon
![Start up DuckieTV and click on the Settings Icon]()

- And then click on the **Torrent** button
![And then click on the Torrent button]()

- Now click on the **Deluge** radio button
![Now click on the Deluge radio button]()

- And then click on the **Reload DuckieTV to use Deluge** button
![And then click on the Reload DuckieTV to use Deluge button]()

- Next, click on the **Deluge Integration** button
![Next click on the Deluge Integration button]()

- Enter the same **Username** and **Password** that you used on the Deluge **HTML Web UI** settings page
![Enter the same Username and Password that you used on the Deluge HTML Web UI settings page]()

- 
![]()

If all went well, you should see a green dot next the the **DuckieTV Deluge Icon** on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Deluge icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Deluge** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Deluge icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
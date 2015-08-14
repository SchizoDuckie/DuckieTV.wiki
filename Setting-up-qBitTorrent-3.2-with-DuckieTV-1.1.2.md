This is a step by step guide on how to set up **qBitTorrent 3.2+** with DuckieTV.
If you are using a version of qBitTorrent prior to 3.2, then see the [Setting up qBitTorrent (pre 3.2) with DuckieTV 1.1.2](https://github.com/SchizoDuckie/DuckieTV/wiki/Setting-up-qBitTorrent-(pre-3.2)-with-DuckieTV-1.1.2) guide.
This guide is based on my installation on a **Windows 7** platform, but this guide should hold true across the other platforms (more or less).

###Pre requisites:###
qBitTorrent **3.2.1** *or newer*. [Get the latest version at the official download site here](http://www.qbittorrent.org/download.php)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **qBitTorrent**, start it up and
###access the Web Ui configuration page.###
- Click on **Tools**, and select **Options**
![Click on Tools, and select Options](http://i.imgur.com/bXbWH7l.png)

- Click on the **Web UI Icon**
![Click on the Web UI Icon](http://i.imgur.com/cY4IVZf.png)

- Enable the Web UI Interface by clicking the **check-box** and enter a **Username** and **Password**
![Enable the Web UI Interface by clicking the check-box and enter a Username and Password](http://i.imgur.com/c6YkD5J.png)

- Click the **Apply** and **OK** buttons
![Click the Apply and OK buttons](http://i.imgur.com/yX22iRc.png)

Start up **DuckieTV** and
###configure the DuckieTV qBitTorrent 3.2+ Integration.###
- Start up **DuckieTV** and click on the **Settings** Icon
![Start up DuckieTV and click on the Settings Icon](http://i.imgur.com/d5R0M1x.png)

- Click on the **Torrent** button
![Click on the Torrent button](http://i.imgur.com/A65dlv9.png)

- Click on the **qBitTorrent 3.2+** radio button
![Click on the qBitTorrent 3.2+ radio button](http://i.imgur.com/tkSGgEh.png)

- Click the **Reload DuckieTV to use qBitTorrent 3.2+** button
![Click the Reload DuckieTV to use qBitTorrent 3.2+ button](http://i.imgur.com/rqQzYlj.png)

- Click on the **qBitTorrent 3.2+ integration** button
![Click on the qBitTorrent 3.2+ integration button](http://i.imgur.com/Dxk1HQs.png)

- Enter the same **username** and **password** that you used on qBitTorrent
![Enter the same username and password that you used on qBitTorrent](http://i.imgur.com/IeMFZGL.png)

- Click on the **Test and Save** button
![Click on the Test and Save button](http://i.imgur.com/mHgFJfc.png)

- You are connected.
![You are connected.](http://i.imgur.com/tdTLQw2.png)

If all went well, you should see a green dot next the the **DuckieTV qBitTorrent Icon** on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV qBitTorrent 3.2+ icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **qBitTorrent 3.2+** and **DuckieTV** and starting them up again. Then click on the **DuckieTV qBitTorrent 3.2+ icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
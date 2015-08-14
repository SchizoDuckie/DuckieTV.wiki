This is a step by step guide on how to set up **&micro;Torrent 3.4.2+ Web UI** with **DuckieTV**.
This guide is based on my installation on a **Windows 7** platform of **&micro;Torrent**, but this guide should hold true across the other platforms (more or less).

###Pre requisites:###
&micro;Torrent **3.4.2** *or newer*. [Get the latest version at the official download site here](https://www.utorrent.com/)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **&micro;Torrent**, start it up and

###access the Web UI configuration page.###
- Click on the **Options** menu entry and select **Preferences**
![Click on the Options menu entry and select Preferences](http://i.imgur.com/nwYP02z.png)

- Now click on **Advanced** to expand the list
![Now click on Advanced to expand the list](http://i.imgur.com/Rn9nUqG.png)

- And then click on **Web UI** to bring up its configuration panel
![And then click on Web UI to bring up its configuration panel](http://i.imgur.com/BZfxEfw.png)

- Click on the **Enable Web UI** check box and then enter a **Username** and **Password**
![Click on the Enable Web UI check box and then enter a Username and Password](http://i.imgur.com/gTUgKlV.png)

- Next, enable the **Alternative Listening Port** by clicking on the check box, and set the port to **8080** if it is not this already.
![Next, enable the Alternative Listening Port by clicking on the check box](http://i.imgur.com/oJZnw4I.png)

- Now click on the **Apply** and **OK** buttons to save your settings.
![Now click on the Apply and OK buttons to save your settings.](http://i.imgur.com/WgSib2k.png)

Start up **DuckieTV** and
###configure the DuckieTV &micro;Torrent Integration.###
- Start up DuckieTV and click on the **Settings** Icon
![Start up DuckieTV and click on the Settings Icon](http://i.imgur.com/jW1va34.png)

- And then click on the **Torrent** button
![And then click on the Torrent button](http://i.imgur.com/ZIr1skY.png)

- Now click on the **&micro;Torrent Web UI** radio button
![Now click on the &micro;Torrent Web UI radio button](http://i.imgur.com/LiBicIG.png)

- And then click on the **Reload DuckieTV to use &micro;Torrent Web UI** button
![And then click on the Reload DuckieTV to use &micro;Torrent Web UI button](http://i.imgur.com/NiA8yi8.png)

- Next, click on the **&micro;Torrent Web UI Integration** button
![Next click on the &micro;Torrent Web UI Integration button](http://i.imgur.com/7BNx9YN.png)

- Enter the same **Username** and **Password** that you used on the &micro;Torrent **Web UI** settings page
![Enter the same Username and Password that you used on the &micro;Torrent Web UI settings page](http://i.imgur.com/wPskbyF.png)

- And press the **Test and Save** button
![And press the **Test and Save** button](http://i.imgur.com/3fA7Kv3.png)

- you are connected!
![you are connected!](http://i.imgur.com/J89f7Tq.png)
If all went well, you should see a green dot next to the **&micro;Torrent Web UI Icon** on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV &micro;Torrent Web UI icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **&micro;Torrent** and **DuckieTV** and starting them up again. To shut down &micro;Torrent properly, **do not use the Window Close X** button, (circled in yellow in the image below), but use the **File** menu and select **Exit**. 
![](http://i.imgur.com/3aMVS5f.png)
 Then click on the **DuckieTV &micro;Torrent Web UI icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
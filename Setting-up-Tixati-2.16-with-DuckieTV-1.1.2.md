![Page under construction](http://i.imgur.com/0tvePNZ.png)

This is a step by step guide on how to set-up **Tixati 2.16+** with DuckieTV.
This guide is based on my installation on the **Windows 7** platform, but this guide should hold true across other platforms (more or less).

###Pre requisites:###
Tixati **2.xx** *or newer*. [Get the latest version at the official download site here](http://www.tixati.com/download/)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **Tixati**, we need to 
###enable the Web UI plugin.###
- Click on **Edit** menu and select **Preferences** 
![Click on Edit menu and select Preferences]()

- Scroll down the **Categories** list, and click on the **Plugins** entry
![Scroll down the Categories list, and click on the Plugins entry]()

- Enable the **Web UI** plugin by clicking on its **check box**
![Enable the Web UI plugin by clicking on its check box]()

Now we can 
###access the Web Ui configuration page.###

- Access the **Web UI** settings page by clicking on  the **Web UI** entry in the **Categories** list.
![Access the Web UI settings page by clicking on the Web UI entry in the Categories list]()

- Enable the **Web Interface** by clicking on its **check box**, then click on the **Apply** and **OK** buttons.
![Enable the Web Interface by clicking on its check box, then click on the Apply and OK buttons]()

Start up **DuckieTV** and
###configure the DuckieTV Tixati Integration.###
- Start up DuckieTV and click on the **Settings** Icon
![Start up DuckieTV and click on the Settings Icon]()

- And then click on the **Torrent** button
![And then click on the Torrent button]()

- Now click on the **Tixati** radio button
![Now click on the Tixati radio button]()

- And then click on the **Reload DuckieTV to use Tixati** button
![And then click on the Reload DuckieTV to use Tixati button]()

- Next, click on the **Tixati Integration** button
![Next click on the Tixati Integration button]()

- Now click on the **Test and Save** button
![Now click on the Test and Save button]()

- You are connected
![You are connected]()

If all went well, you should see a green dot next the the **DuckieTV Tixati Icon** on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Tixati icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Tixati** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Tixati icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
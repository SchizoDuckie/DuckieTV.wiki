![Page under construction](http://i.imgur.com/0tvePNZ.png)

This is a step by step guide on how to set-up **Transmission Bittorrent 2.84+** with **DuckieTV**.
This guide is based on my installation on a **Windows 7** platform of **Transmission-Qt**, the windows flavour of **Transmission**, but this guide should hold true across the other platforms (more or less).

###Pre requisites:###
Transmission Bittorrent **2.84** *or newer*. [Get the latest **Mac & Unix** version at the official download site here](http://www.transmissionbt.com/download/) [And **Windows** version at the official download site here](http://sourceforge.net/projects/trqtw/)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed Transmission start it up, and

###access the Web Ui configuration page.###
- Click on the **Tools** menu entry
![Click on the Tools menu entry](http://i.imgur.com/Q5JOt5f.png)

- And select **Options**
![And select Options](http://i.imgur.com/yEG0wly.png)

- Click on the **Arrow** next to the **Plugins** option to expand the list
![Click on the Arrow next to the Plugins option to expand the list](http://i.imgur.com/ibNEzmd.png)

- And scroll down to the **HTML Web UI** and click on that entry
![And scroll down to the HTML Web UI and click on that entry](http://i.imgur.com/2hIFB3J.png)

- Tick the **Enable Password** check box
![Tick the Enable Password check box](http://i.imgur.com/YLLyUeh.png)

- And enter a **Username** and **Password**
![And enter a Username and Password](http://i.imgur.com/at7Mma0.png)

- Change the **Port** number to 9091
![Change the Port number to 9091](http://i.imgur.com/feFZSeJ.png)

- Click on the **Save** button
![Click on the Save button](http://i.imgur.com/uAWEn7V.png)

Start-up DuckieTV and
###configure the DuckieTV Vuze Integration.###
- Start-up DuckieTV and click on the **Settings** Icon
![Start-up DuckieTV and click on the Settings Icon](http://i.imgur.com/pVGwh66.png)

- And then click on the **Torrent** button
![And then click on the Torrent button](http://i.imgur.com/4Wjhr9B.png)

- Now click on the **Vuze** radio button
![Now click on the Vuze radio button](http://i.imgur.com/KltACs7.png)

- And then click on the **Reload DuckieTV to use Vuze** button
![And then click on the Reload DuckieTV to use Vuze button](http://i.imgur.com/V8o8j27.png)

- Next, click on the **Vuze Integration** button
![Next click on the Vuze Integration button](http://i.imgur.com/deBWtie.png)

- Enter the same **Username** and **Password** that you used on the Vuze **HTML Web UI** settings page
![Enter the same Username and Password that you used on the Vuze HTML Web UI settings page](http://i.imgur.com/on4dYqV.png)

- 
![]()

If all went well, you should see a green dot next the the Vuze Icon on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the DuckieTV **Transmission icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both Transmission and DuckieTV and starting them up again. Then click on the DuckieTV **Transmission icon** to try establishing a connection.
- Still not connected? Check the DuckieTV console log for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on GitHub [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on Reddit [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
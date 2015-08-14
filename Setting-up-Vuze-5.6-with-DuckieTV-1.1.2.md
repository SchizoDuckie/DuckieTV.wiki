![Page under construction](http://i.imgur.com/0tvePNZ.png)

This is a step by step guide on how to set-up **Vuze Bittorrent 5.6+** with DuckieTV.
This guide is based on my installation on the **Windows 7** platform, but this guide should hold true across other platforms (more or less).

###Pre requisites:###
Vuze Bittorrent **5.6.x.x** *or newer*. [Get the latest version at the official download site here](https://www.vuze.com/)

Azureus HTML WebUI **0.6.x** *or newer*. [Installed using the Vuze Plugin manager, described below.]() 

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)


Once you have installed **Vuze Bittorrent** (I recommend using the *customize* option so you can *decline* all the additional *giftware*), you next need to install the **Web UI plugin**. So Start **Vuze** up, and

###access the Vuze Plugin Manager.###
- Click on the **Plugin** menu entry
![Click on the Plugin menu entry](http://i.imgur.com/5Ims0iP.png)

- And select the **Installation Wizard**
![And select the Installation Wizard](http://i.imgur.com/LzazNwZ.png)

- Click on the **Next** button
![Click on the Next button](http://i.imgur.com/zHotVna.png)

- Scroll down until you find the Azureus HTML WebUI, enable it by clicking its **check box** and press the **Next** button

![Scroll down until you find the Azureus HTML WebUI, enable it by clicking its check box and press the Next button](http://i.imgur.com/hKHIAJe.png)

- Click on the **Install for All Users** radio button, then click the **Finish** button.
![Click on the Install for All Users radio button, then click the Finish button.](http://i.imgur.com/ymw4iSs.png)

- Press the **Install** button to load the plugin.
![Press the Install button to load the plugin.](http://i.imgur.com/3hCnkJQ.png)

- And press the **Restart Vuze Now** button to complete the plugin integration.
![And press the Restart Vuze Now button to complete the plugin integration.](http://i.imgur.com/Ejp8VYW.png)

Now we can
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

Start up **DuckieTV** and
###configure the DuckieTV Vuze Integration.###
- Start up DuckieTV and click on the **Settings** Icon
![Start up DuckieTV and click on the Settings Icon](http://i.imgur.com/pVGwh66.png)

- And then click on the **Torrent** button
![And then click on the Torrent button](http://i.imgur.com/4Wjhr9B.png)

- Now click on the **Vuze** radio button
![Now click on the Vuze radio button](http://i.imgur.com/KltACs7.png)

- And then click on the **Reload DuckieTV to use Vuze** button
![And then click on the Reload DuckieTV to use Vuze button](http://i.imgur.com/V8o8j27.png)

- Next, click on the **Vuze Integration** button
![Next click on the Vuze Integration button](http://i.imgur.com/deBWtie.png)

- Enter the same **Username** and **Password** that you used on the Vuze **HTML Web UI** settings page
![Enter the same Username and Password that you used on the Vuze HTML Web UI settings page](http://i.imgur.com/SNhLgPl.png)

- Now click on the **Test and Save** button
![Now click on the Test and Save button](http://i.imgur.com/VMJtK2z.png)

- You are connected
![You are connected]()

If all went well, you should see a green dot next the the **DuckieTV Vuze Icon** on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Vuze icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Vuze** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Vuze icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
![Page under construction](http://i.imgur.com/0tvePNZ.png)

This is a step by step guide on how to set-up **Tixati 2.16+** with DuckieTV.
This guide is based on my installation on the **Windows 7** platform, but this guide should hold true across other platforms (more or less).

###Pre requisites:###
Tixati **2.xx** *or newer*. [Get the latest version at the official download site here](http://www.tixati.com/download/)

DuckieTV **1.1.2** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)

Once you have installed **Tixati**, we need to 
###access the Web Interface settings page.###

- Click on the **Settings Icon**
![Click on the Settings Icon](http://i.imgur.com/7NNKfeR.png)

- Scroll down the **User Interface** list and click on the **Web Interface** entry
![Scroll down the User Interface list and click on the Web Interface entry](http://i.imgur.com/VkcmADu.png)

- Select **On** from the pull down list on the **Activate Web Interface** option
![Select On from the pull down list on the Activate Web Interface option](http://i.imgur.com/YbLDa3X.png)

- Enter a **Username** and **Password** in the **Users input box**
![Enter a Username and Password in the Users input box](http://i.imgur.com/yaQRacW.png)
Note the **/** separating the username and password, a requirement for this panel.

- Now click on the **Close** button
![Now click on the Close button](http://i.imgur.com/jboef4l.png)

Start up **DuckieTV** and
###configure the DuckieTV Tixati Integration.###
- Start up DuckieTV and click on the **Settings** Icon
![Start up DuckieTV and click on the Settings Icon](http://i.imgur.com/no9A2x9.png)

- And then click on the **Torrent** button
![And then click on the Torrent button](http://i.imgur.com/YGIfolg.png)

- Now click on the **Tixati** radio button
![Now click on the Tixati radio button](http://i.imgur.com/tTWS3nP.png)

- when the **Authentication Required** Chrome pop-up appears, enter the Tixati Web Interface **Username** and **Password** and click on the **Log In** button
![If an Authentication Required pop-up appears, enter the Tixati Web Interface Username and Password and click on the Log In button](http://i.imgur.com/8Ie27WW.png)

- You are connected
![You are connected](http://i.imgur.com/Cb0AvTF.png)

If all went well, you should see a green dot next to the **DuckieTV Tixati Icon** on the left hand side.

###Problems?###
- If you previously tried a connection and failed, and subsequently followed this guide and are still not connected, first try clicking on the **DuckieTV Tixati icon** on the left. This will retry the connection attempt.
- If the connection is still not established, try closing both **Tixati** and **DuckieTV** and starting them up again. Then click on the **DuckieTV Tixati icon** to try establishing a connection.
- Still not connected? Check the **DuckieTV console log** for errors, by pressing the **F12** key to open the development tools page, and clicking on the **console** tab to view the log.
![Errors](http://i.imgur.com/5HfVWcz.png) 
and feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
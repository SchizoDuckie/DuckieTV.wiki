###References###
In this guide, I will be using:

 *PROD* to refer to the *Production DuckieTV Browser Extension* version (from the Chrome Google Webstore), and

 *DEV* to refer to the *Development DuckieTV Browser Extension* version (from GitHub).

 *NIGHTLY* to refer to the Nightly build package of DEV, and 

 *SOURCE* to refer to the GitHub source Development version of DEV, to save my aching fingers some work ;-)

###Installation###
So you are keen to try out the greatest and latest version of DuckieTV. Terrific.


**Fair warning:** *DEV* is a work in progress. You may find incomplete features and/or come across unexpected errors or surprises.


This is a step by step guide on how to install the latest *DEV* version for Chrome Browsers.


###Pre requisites:###
You have the choice of using 

- (1) *SOURCE*: the *DEV* from the GitHub source,

**OR**

- (2) *NIGHTLY*: the *DEV* from the Nightly builds.

The code is the same. The only difference between the two is that the Nightly builds are packaged in the same way as the Chrome Webstore, but is not suitable for your own debugging. If you want to read or change the code then I recommend option (1) *SOURCE*.

- for (1) *SOURCE*

  - DuckieTV **GitHub source Development version**. [Get the latest version at the official download site here](https://github.com/SchizoDuckie/DuckieTV/archive/angular.zip)

- for (2) *NIGHTLY*

  - DuckieTV **Nightly Build packaged version** [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases)

###Backup###
If you have been using a *PROD* version, you may want to clone it's Database for use with *DEV*. To do this you need to
- start **DuckieTV** and click on the **Settings Icon**
![](http://i.imgur.com/pGuuzVt.png)
- click on the **Backup** button
![](http://i.imgur.com/uCVi8RR.png)
- and then on the **Create Database Backup** button
![](http://i.imgur.com/NaCxjXi.png)
- and now click on the **Backup Ready! Click to Download** button
![](http://i.imgur.com/46tYjjx.png)
- and then click on the **Save** button to store your backup.
![](http://i.imgur.com/VS30B9O.png)

###Extracting the archive###
- for (1) *SOURCE*
  - Extract the **DuckieTV-angular.zip** archive to your favourite development directory/folder.

- for (2) *NIGHTLY*
  - Extract the **DuckieTV-mmddyyyy-chrome-xxxxxx.zip** archive to your favourite development directory/folder.
  - skip to the [[Load the Browser Extension section|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-DuckieTV-Chrome-Browser-Extension#load-the-browser-extension]] below.

###Additional manifest setup for the SOURCE package###
**Choose to**  
####Set up for DuckieTV in *TAB mode* ####
  *TAB mode* allows you to launch DuckieTV by clicking on a **new Chrome Browser TAB**
  - *TAB* mode is the default configuration, no additional set up is required.

**OR to**   

####Set up for DuckieTV in *Button mode*####
  *Button mode* allows you to launch DuckieTV by clicking on the **DuckieTV Icon** placed near the right side of the Chrome Browser Address bar.
  - Find and rename the file called **manifest.json** to **manifest-tab.json**.
  - Find and rename the file called **manifest-app.json** to **manifest.json**.

  *Reminder:* the *NIGHTLY* comes in a *NEWTAB* or *BROWSERACTION* package. There is no need to rename the manifest.json files. 

Now we can
###Load the Browser Extension###
- Start by clicking on the Chrome Browser Customize menu button (also know as the Hamburger button)
![](http://i.imgur.com/4soy5Df.png)
- And scroll down the list to **More Tools** and select the **Extensions** menu entry
![](http://i.imgur.com/QHfJuPC.png)
- now click on the **Developer Mode** check box
![](http://i.imgur.com/BwIZANp.png)
- next we click on the **Load Unpacked Extension** button
![](http://i.imgur.com/y5HBbDl.png)
- and find where you saved the **unpacked archive** and click on the **OK** button
![](http://i.imgur.com/ob1QN2w.png)

###Note:###
You may wish to disable *PROD* to prevent confusion with TABs or Buttons, so
- find your *PROD* entry in the extensions list, and click on the **Enabled** check box so that it is no longer ticked
![](http://i.imgur.com/obc3UFi.png)

Now you can
###Start up *DEV*###
- Click on your new TAB, or Button to launch it. You are now running the *DEV* version!!

###Additional Notes###
**(i)** To Import your backup to populate the new *DEV* Database
- at the **You have not Series Yet!** page click on the **You can Also Import a Backup** button
![](http://i.imgur.com/RheNjW5.png)
- and then click on the **Choose a Backup to Load** button
![](http://i.imgur.com/I0UAbsN.png)
- **Select** your backup and click on the **Open** button
![](http://i.imgur.com/iKvAzZ7.png)
- and wait until the import is complete.


**(ii)** *DEV* does not Auto-Update its code as *PROD* can, so if you want to continue using the latest *DEV* version you will need to regularly fetch it again [[here|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-DuckieTV-Chrome-Browser-Extension#pre-requisites]].
After unpacking the archive, you need to let Chrome know of the change.
###Refresh Browser Extension###
- from your Chrome Browser, access the Extensions page and find the existing *DEV* extension
- and click on the **Reload** link to update the Browser.
![](http://i.imgur.com/JB63UDl.png)

###Problems?###
- feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
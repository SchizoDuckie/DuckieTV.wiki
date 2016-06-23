###References###
In this guide, I will be using:

 *PROD* to refer to the *Production Standalone DuckieTV* version (the published release), and

 *DEV* to refer to the *Development Standalone DuckieTV* version (the GitHub source).

 *NIGHTLY* to refer to the Nightly build package of DEV, and 

 *SOURCE* to refer to the GitHub source Development version of DEV, to save my aching fingers some work ;-)


###Installation###
So you are keen to try out the greatest and latest version of DuckieTV. Terrific.


**Fair warning:** *DEV* is a work in progress. You may find incomplete features and/or come across unexpected errors or surprises.


This is a step by step guide on how to install the latest *DEV* version for Windows.
This guide is based on my installation on the **Windows 7** platform, but should hold true for other platforms (more or less).


###Pre requisites:###
Choose between

  - (1) *SOURCE*: the DuckieTV GitHub archive and NWJS pairing.

**OR**

  - (2) *NIGHTLY*: the Self Installing Nightly package.

While the *NIGHTLY* build is simpler to install, it does not give you the option to use an alternate database location, and is not ideal for debugging. if you want to read or change the code then choose *SOURCE*. 

- for (1) *SOURCE*

  - NW.js **0.12.3**. [Get NWJS 0.12.3 at the official download site here](http://dl.nwjs.io/v0.12.3/) and click on the *nwjs-v0.12.3* for your platform (example: nwjs-v0.12.3-win-ia32.zip).

  **Note:** if you want to use the latest NWJS version then [[jump here for alternate download location|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-Windows-DuckieTV-Standalone#alternate-download-locations-for-the-latest-nwjs-versions]].

  - DuckieTV **Development version**. [Get the latest DuckieTV version for NWJS0.12.3 at the official download site here](https://github.com/SchizoDuckie/DuckieTV/archive/angular.zip)

- for (2) *NIGHTLY*

  - DuckieTV **Nightly build version**. [Get the latest version for your platform at the official download site here](https://github.com/DuckieTV/Nightlies/releases)

###Backup###
before continuing, consider making a backup of your existing DuckieTV database, just in case it is ever needed.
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

###Extracting the archives###

- for (1) *SOURCE*
  - Extract the **DuckieTV-angular.zip** archive to your favourite development directory/folder.
  - and do the same for the __nwjs-v\*-\*.\*__ archive.
  - now copy all the files from the __nwjs-v\*-\*.\*__ folder to the **DuckieTV-angular** folder.

- for (2) *NIGHTLY*
  - Launch the program to install *DEV*.

###Using prior Databases###
If you were previously using a *PROD* release, you can choose to continue using that Database with your *DEV* version.

**Warning:** *DEV* may upgrade the Database to suit its current needs, so it is not recommended that you subsequently start up *PROD*, until it has been upgraded to the same (or newer) version as *DEV*, because the Database may no longer be compatible. 

If you would rather keep the Databases separate then you need to

###Change *DEV* Database location###
- for (1) *SOURCE*

  - Find the file called **package.json** and edit it with you favourite Plain-Text Editor.
  - look for line **108** `  "name": "DuckieTV-Standalone",` and change it,

    for example: `  "name": "DuckieTV-Standalone-Dev",`
  - and **save** your change.

- for (2) *NIGHTLY*

  - Skip to the [[Start up DEV section|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-Windows-DuckieTV-Standalone#start-up-dev]].

###Start up *DEV*###
- for (1) *SOURCE*

  - find the program **NWJS** and launch it. You are now running the *DEV* version!!

- for (2) *NIGHTLY*

  - find the program **DuckieTV** and launch it. You are now running the *DEV* version!!


###Additional Notes###
**(i)** If you changed the *DEV* Database location, you will want to Import your backup to populate the new Database
- At the **You have no Series yet!** page, click the **You can also Import a Backup** button
![](http://i.imgur.com/GibvNjr.png)
- and click on the **Choose a Backup to Load** button
![](http://i.imgur.com/MLjwlzn.png)
- **Select** your backup and click on the **Open** button
![](http://i.imgur.com/iKvAzZ7.png)
- and wait until the import is complete.


**(ii)** *DEV* does not Auto-Update its code as *PROD* can, so if you want to continue using the latest *DEV* version you will need to regularly fetch it again [[here|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-Windows-DuckieTV-Standalone#pre-requisites]].

###Problems?###
- feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)


###Alternate Download locations for the latest NWJS versions###
- for (1) *SOURCE*

  The current *angular* tree of the DuckieTV source only supports NWJS 0.12.3.
  The *NWJS0.14.6* tree of the DuckieTV source supports any of newer versions of NWJS, but for best compatibility, DuckieTV prefers NWJS LTS (Long Term Support) SDK (Software Development Kit) 0.14.x versions.
  You could also download NWJS 0.15 or even 0.16 (beta) but you run a higher risk that DuckieTV may have incompatibilities.

  - NW.js LTS SDK **0.14.x**. [Get the current LTS SDK version at the official download site here](http://nwjs.io/downloads/)

  - DuckieTV **Development version**. [Get the latest DuckieTV version for NWJS0.14.x at the official download site here](https://github.com/SchizoDuckie/DuckieTV/archive/nwjs0.14.6.zip)

[[Return back to next step|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-Windows-DuckieTV-Standalone#backup]]
###Pre requisites:###
  - NW.js **0.12.3**. [Get NWJS 0.12.3 at the official download site here](http://dl.nwjs.io/v0.12.3/) and click on the *nwjs-v0.12.3* for your platform (example: nwjs-v0.12.3-win-ia32.zip).

  **Note:** if you want to use the latest NWJS version then [[jump here for alternate download location|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-Windows-DuckieTV-Standalone-SOURCE#alternate-download-locations-for-the-latest-nwjs-versions]].

  - DuckieTV **Development version**. [Get the latest DuckieTV version for NWJS0.12.3 at the official download site here](https://github.com/SchizoDuckie/DuckieTV/archive/angular.zip)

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
  - Extract the **DuckieTV-angular.zip** archive to your favourite development directory/folder.
  - and do the same for the __nwjs-v\*-\*.\*__ archive.
  - now copy all the files from the __nwjs-v\*-\*.\*__ folder to the **DuckieTV-angular** folder.

###Using prior Databases###
If you were previously using a *PROD* release, you can choose to continue using that Database with your *DEV* version.

**Warning:** *DEV* may upgrade the Database to suit its current needs, so it is not recommended that you subsequently start up *PROD*, until it has been upgraded to the same (or newer) version as *DEV*, because the Database may no longer be compatible. 

If you would rather keep the Databases separate then you need to

###Change *DEV* Database location###
  - Find the file called **package.json** and edit it with you favourite Plain-Text Editor.
  - look for line **108** `  "name": "DuckieTV-Standalone",` and change it,

    for example: `  "name": "DuckieTV-Standalone-Dev",`
  - and **save** your change.

###Start up *DEV*###
  - find the program **NWJS** and launch it. You are now running the *DEV* version!!

###Additional Notes###
**(i)** If you changed the *DEV* Database location, you will want to Import your backup to populate the new Database
- At the **You have no Series yet!** page, click the **You can also Import a Backup** button
![](http://i.imgur.com/GibvNjr.png)
- and click on the **Choose a Backup to Load** button
![](http://i.imgur.com/MLjwlzn.png)
- **Select** your backup and click on the **Open** button
![](http://i.imgur.com/iKvAzZ7.png)
- and wait until the import is complete.


**(ii)** *DEV* does not Auto-Notify you that a new version is available as *PROD* can, so if you want to continue using the latest *DEV* version, you will need to regularly fetch it again [[here|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-Windows-DuckieTV-Standalone-SOURCE#pre-requisites]].

###Problems?###
- feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)


###Alternate Download locations for the latest NWJS versions###
  The current *angular* tree of the DuckieTV source only supports NWJS 0.12.3.
  The *nwjs0.14.x* tree of the DuckieTV source supports any of newer versions of NWJS, but for best compatibility, DuckieTV prefers NWJS LTS (Long Term Support) SDK (Software Development Kit) 0.14.x versions.
  You could also download NWJS 0.15 or even 0.16(beta) but you run a higher risk that DuckieTV may have incompatibilities.

  - NW.js LTS SDK **0.14.x**. [Get the current LTS SDK version at the official download site here](http://nwjs.io/downloads/)

  - DuckieTV **Development version**. [Get the latest DuckieTV version for NWJS0.14.x at the official download site here](https://github.com/SchizoDuckie/DuckieTV/archive/nwjs0.14.x.zip)

[[Return back to next step|https://github.com/SchizoDuckie/DuckieTV/wiki/How-to-Install-a-Development-version-of-the-Windows-DuckieTV-Standalone-SOURCE#backup]]
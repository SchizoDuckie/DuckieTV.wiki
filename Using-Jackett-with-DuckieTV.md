Many of the public Torrent trackers that DuckieTV uses as Search Engines (SE) are now using cloudflare protection. This may prevent some Dtv SE from working.     
You can use the [Jackett](https://github.com/Jackett/Jackett) proxy to access your favourite open/semi-private/private trackers as DuckieTV SE.    This app in combination with the [Flaresolverr](https://github.com/FlareSolverr/FlareSolverr) app should also allow most cloudflare protected sites to be used with Dtv as well.     
The only exceptions are site that are using the cloudflare HCaptcha challenges. Flaresolverr cannot resolve those at the time.      
For a list of supported trackers visit [supported trackers](https://github.com/Jackett/Jackett/blob/master/README.md#supported-systems)
***
# Index    

[[Pre requisites:|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#pre-requisites]]   
[[Install the Jackett service|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#install-the-jackett-service]]   
[[Install the Flaresolverr service|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#install-the-flaresolverr-service]]   
[[Configure your Jackett Indexers|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#configure-your-jackett-indexers]]   
[[Adding DuckieTV Search Engines from the Jackett Dashboard|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#adding-duckietv-search-engines-from-the-jackett-dashboard]]   
[[Testing a DuckieTV Jackett Engine connection with the Jackett service|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#testing-a-duckietv-jackett-engine-connection-with-the-jackett-service]]   
[[Enabling a DuckieTV Jackett Engine|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#enabling-a-duckietv-jackett-engine]]   
[[Disabling a DuckieTV Jackett Engine|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#disabling-a-duckietv-jackett-engine]]   
[[Removing a DuckieTV Jackett Engine|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#removing-a-duckietv-jackett-engine]]   
[[Jackett Tips and Tricks|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#jackett-tips-and-tricks]]   
[[DuckieTV Jackett problems and solutions|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#duckietv-jackett-problems-and-solutions]]   
***
### Pre requisites:   
Jackett **0.20.860** *or newer*. [Get the latest version at the official download site here](https://github.com/Jackett/Jackett/releases/latest)   
FlareSolverr **3.3.13** *or newer*. [Get the latest version at the official download site here](https://github.com/FlareSolverr/FlareSolverr/releases)     
If the official Flaresolverr is not resolving the cloudlfare challenges for you, consider using [this Flaresolverr fork here](https://github.com/21hsmw/FlareSolverr).
On my win10 I've been using my desktop docker with this flaresolverr image with success. Its based on the official Flaresolverr but has more current patches.

~~DuckieTV **1.1.5** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~     
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest) 

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Install the Jackett service
Follow the installation notes at the official Jackett GitHub:
- ![](http://i.imgur.com/G5EOTeN.png)**Windows** Visit [installation on Windows](https://github.com/Jackett/Jackett/blob/master/README.md#installation-on-windows)
- ![](http://i.imgur.com/Tm3GZN1.png)**Linux** Visit [installation on Linux amdx64](https://github.com/Jackett/Jackett/blob/master/README.md#install-on-linux-amdx64) or [Linux armv7+](https://github.com/Jackett/Jackett/blob/master/README.md#install-on-linux-armv7-or-above)
- ![](http://i.imgur.com/mntPFcL.png)**MacOS** Visit [installation on MacOS](https://github.com/Jackett/Jackett/blob/master/README.md#installation-on-macos)
- ![](http://i.imgur.com/5UwmRVR.png)**Android** *sorry, not currently supported*

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Install the Flaresolverr service
Follow the installation notes at the official Flaresolverr GitHub:
- ![](http://i.imgur.com/G5EOTeN.png)**Windows** Visit [installation on Windows](https://github.com/FlareSolverr/FlareSolverr#precompiled-binaries)
- ![](http://i.imgur.com/Tm3GZN1.png)**Linux** Visit [installation on Linux](https://github.com/FlareSolverr/FlareSolverr#precompiled-binaries) 
- ![](http://i.imgur.com/mntPFcL.png)**MacOS** Visit [installation on MacOS](https://github.com/FlareSolverr/FlareSolverr#docker)
- ![](http://i.imgur.com/5UwmRVR.png)**Android** *sorry, not currently supported*

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Configure your Jackett Indexers
From your Chrome Browser access the *Jackett Dashboard* at http://127.0.0.1:9117.     
if you are also using Flaresolverr then add the Flaresolverr address in the *FlareSolverr API URL:* box, typically `http://127.0.0.1:8191`.     
Now add which ever *Indexers* you plan to connect to DuckieTV.    
An example for adding ThePirateBay is below:     
![](http://i.imgur.com/EyXmynP.png)
![](http://i.imgur.com/osp1Lsj.png)
![](http://i.imgur.com/1FIrSOv.png)

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Adding DuckieTV Search Engines from the Jackett Dashboard
Below is an example of adding *ThePirateBay* from the Jackett Dashboard for use by DuckieTV     
- access the DuckieTV *Settings,Jackett Search Engines* panel and click on the **Add New** button to open a *Jackett Search Engines* dialogue    
  ![](http://i.imgur.com/XH6asnb.png)
- (1) Enter a name for your Jackett search engine for use by DuckieTV in the **Search Engine Name** box    
- (2) access the *Jackett Dashboard* on your Chrome Browser and copy the **API key** to your clipboard    
- (3) and paste it in the **Jackett ApiKey** box of the DuckieTV *Jackett Search Engine* dialogue    
- (4) from the *Jackett Dashboard* click on the **copy Torznab feed** button for ThePirateBay    
- (5) and paste it in the **Jackett Torznab** box of the DuckieTV *Jackett Search Engines* Dialogue    
- (6) By default DuckieTV will use the *Jackett Admin API* for its searches. However, if you have set a *Jackett Admin password*, then you must use the *Torznab API*, by clicking on the **Use the Torznab API** check-box.
- (7) press the **Save New Engine** button to store your changes.
- (8) press the **Enable** button to activate the SE.
  ![](http://i.imgur.com/2JLfPi5.png)
  ![](http://i.imgur.com/34hpx2x.png)
- Note: If you want to replace any of the default Search Engines on DuckieTV with ones from Jackett, then use the same name, which is case sensitive.    
  To view the case sensitive names of the default Search Engines, use the **Show Default Engines** button, which will display them at the bottom of the Jackett list.   
  ![](http://i.imgur.com/u7q76ue.png)
  ![](http://i.imgur.com/e4Xkc0L.png)

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Testing a DuckieTV Jackett Engine connection with the Jackett service
**Note:** The *Test* button is available only if you are using the *Admin API*. If you have set a password on the Jackett Server Dashboard and are therefore using the *Torznab API*, then DuckieTV cannot access the *Admin Test* service.     

Click on the **Test** button to check your *Jackett SE* is defined correctly.
![](http://i.imgur.com/73HejGS.png)
- If the icon shows ![](http://i.imgur.com/Y28INnP.png), then the test was successful.
- If the icon shows something similar to ![](http://i.imgur.com/RX53Hg6.png), then there has been a problem.
   - Use the *Jackett Dashboard* to test that SE. If it fails then the problem is not with DuckieTV.
    ![](http://i.imgur.com/oRcosR7.png)
   - If the *Jackett Dashboard* test is successful while the DuckieTV test was not, then edit your DuckieTV Jackett entry using the **Edit** button and correct your details in the Jackett Dialogue and click on the **Update Search Engine** button.
![](http://i.imgur.com/uwUfFEa.png)
![](http://i.imgur.com/jVcKIhX.png)
    ### Problems?
    - Check your Jackett service is up and running by accessing the Jackett Dashboard    
    - Check your firewall and Security settings    
    - If the Jackett Dashboard *TEST* fails, consider raising a problem with the Jackett team [here](https://github.com/Jackett/Jackett/issues/new)     
    - You could try using the *Torznab* API instead of the *Admin* API on the DuckieTV Jackett settings dialogue.     
        The Jackett proxy is currently undergoing lots of development, and while the *Admin* API is the preferred method, the *Torznab* API is the more established method, and less likely to break between Jackett releases.    
    - consider raising a DuckieTV ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submitting a post on the DuckieTV **Sub-Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)   

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Enabling a DuckieTV Jackett Engine   
Click on the **Enable** button to make DuckieTV use this Jackett Search Engine.    
If there is a default Search Engine matching the same case sensitive name, then that default SE will be replaced by your Jackett SE.    
![](http://i.imgur.com/UoA49j6.png)

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Disabling a DuckieTV Jackett Engine
Click on the **Disable** button to prevent DuckieTV using this Jackett Search Engine.   
If the default Search Engine of the same name exists, this will be automatically Enabled.    
![](http://i.imgur.com/khKUKTT.png)

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Removing a DuckieTV Jackett Engine
Click on the **Delete** button to remove your Jackett Search Engine from DuckieTV.
![](http://i.imgur.com/aki3vaY.png)

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### Jackett Tips and Tricks
I recommend adding Jackett Indexers individually for use with Dtv.     
Jackett has an **aggregate search** feature. It allows you to do a general search using **all** the *Indexers* that you have defined on your *Jackett Dashboard*.    
**Note:** If any one of the Jackett individual indexers is broken or takes longer than 30 seconds to respond, then this will severely impact the aggregate indexer performance, and may even cause DuckieTV to timeout while waiting for results.    
If one or more of the indexer require Flaresolverr to resolve the cloudflare protection, then this will extend the response time even further.     
For this reason, I do not recommend using the aggregate indexer.

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
### DuckieTV Jackett problems and solutions
If you are having regular trouble downloading torrents from a Jackett indexer, there may be an alternative download link available.      

As you may know, Jackett essentially scrapes the HTML from the indexers' site's search results page, and returns to DuckieTV a list of torrents, their download links, and other details.     
Those indexers' sites that present the torrent download links on their main search results page usually work 100% reliably with DuckieTV so far.     
But indexers that require Jackett to navigate to a secondary torrents-details page to provide a magnet download link can sometimes cause DuckieTV issues, such as the download link not being resolved when DuckieTV tries to pass it to its  connected torrent client for processing.      

Below are a list of indexers that have alternate download links available:      
[[1337x|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#1337x]]   
[[ArenaBG|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#arenabg]]   
[[LimeTorrents|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#limetorrents]]   
[[TorrentDownloads|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#torrentdownloads]]   

If you need other Jackett Indexers modified to provide an alternate download link, then raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new) and we may be able to amend the indexer on Jackett to provide an alternate download link for use with DuckieTV.

### 1337x
To switch the Jackett Indexer **1337x** to the alternate *Download Link* do the following:     
- (1) access your Jackett Dashboard and click the *wrench* icon to edit your 1337x indexer
- (2) change the *Download Link* from *magnet* to *.torrent*
- (3) click the *Okay* button to save your change.
  ![](https://i.imgur.com/tVg51QA.png)

### ArenaBG
To switch the Jackett Indexer **ArenaBG** to the alternate *Download Link* do the following:     
- (1) access your Jackett Dashboard and click the *wrench* icon to edit your ArenaBG indexer
- (2) change the *Download Link* from *magnet* to *.torrent*
- (3) click the *Okay* button to save your change.
  ![](https://i.imgur.com/5yUQcMK.png)

### LimeTorrents
To switch the Jackett Indexer **LimeTorrents** to the alternate *Download Link* do the following:      
- (1) access your Jackett Dashboard and click the *wrench* icon to edit your LimeTorrents indexer
- (2) change the *Download Link* from *magnet* to *iTorrents.org*
- (3) click the *Okay* button to save your change.
  ![](https://i.imgur.com/tPMe86m.png)

### TorrentDownloads
To switch the Jackett Indexer **TorrentDownloads** to the alternate *Download Link* do the following:      
- (1) access your Jackett Dashboard and click the *wrench* icon to edit your TorrentDownloads indexer
- (2) change the *Download Link* from *magnet* to *iTorrents.org*
- (3) click the *Okay* button to save your change.
  ![](https://i.imgur.com/IXA3yHd.png)

[[Return to Index|https://github.com/SchizoDuckie/DuckieTV/wiki/Using-Jackett-with-DuckieTV#index]]
***
- If there are any errors with this presentation, then kindly raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)

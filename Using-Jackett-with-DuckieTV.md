![](http://i.imgur.com/0tvePNZ.png)

# Using Jackett with DuckieTV

You can use Jackett to access your favourite open/semi-private/private trackers as DuckieTV Search Engines.     

***
### Pre requisites:   
Jackett **0.7.xxxx** *or newer*. [Get the latest version at the official download site here](https://github.com/Jackett/Jackett/releases)    

DuckieTV **1.1.5** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)

***
### Install Jackett
Follow the installation notes at the official Jackett GitHub:
- Windows https://github.com/Jackett/Jackett/blob/master/README.md#installation-on-windows
- Linux https://github.com/Jackett/Jackett/blob/master/README.md#installation-on-linux
- osX https://github.com/Jackett/Jackett/blob/master/README.md#installation-on-osx
- Android *sorry, not currently supported*
***
### Configure Jackett
From your Chrome Browser access the Jackett WEBUI at http://127.0.0.1:9117/Admin/Dashboard, and add which ever indexers you plan to connect to DuckieTV.    
An example for adding ThePirateBay is below:     
![](http://i.imgur.com/yPJDh1Q.png)
![](http://i.imgur.com/osp1Lsj.png)
![](http://i.imgur.com/1FIrSOv.png)
***
### Adding DuckieTV Search Engines from Jackett
Below is an example of adding *ThePirateBay* from Jackett to DuckieTV     
- access the DuckieTV *Settings,Jackett Search Engines* panel
- click on the *Add new* button to open a Jackett dialogue
- access the Jackett Dashboard on your Chrome Browser and copy the API key to your clipboard
- and paste it in the ApiKey box of the DuckieTV Jackett Dialogue
- from the Jackett Dashboard click on the copy Torznab feed button for ThePirateBay
- and paste it in the torznab box of the DuckieTV Jackett Dialogue
- Enter a name for your Jackett search engine for use by DuckieTV
    note: If you want to replace any of the default Search Engines on DuckieTV with ones from Jackett, use the same name. 
- By default DuckieTV will use the Jackett Admin API for its searches. But you may choose to use the Torznab API if you need to, by clicking on the UseTorznab check-box.
- press the Save button to store your changes.
***
### Testing a DuckieTV Jackett Engines
Click on the Test button to check your Jackett SE is defined correctly.
- If the icon shows this, then the test was successfull.
- If the icon shows this, then there has been a problem.
   - Use the Jackett Dashboard to test that SE. If it fails then the problem is not with DuckieTV.
   - If the Jackett Daskboard test is successfull, edit your DuckieTV Jackett entry using the Edit button and correct your details in the Jackett Dialogue and Save.
![]()
***
### Enabling a DuckieTV Jackett Engine   
Click on the Enable button to make DuckieTV use this Jackett Serch Engine. If there is a default Search Engine with the same name, this default SE will be replaced by your Jackett SE.
![]()
***
### Disabling a DuckieTVB Jackett Engine
Click on the Disable button to prevent DuckieTV using this Jackett Search Engine. If the default Search Engine of the same name exists, this will be automatically Enabled.
![]()
***
### Removing a DuckieTV Jackett Engine
Click on the Delete button to remove your Jackett Search Engine from DuckieTV.
![]()
***
- If there are any errors with the answers to these FAQs, or you want a new question answered, then kindly raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)

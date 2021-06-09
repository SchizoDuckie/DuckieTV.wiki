This is a guide to help you set up DuckieTV 1.1.5+ with a **Transmission Service Provider**.    

This guide uses the *justseed.it transmission seed box service* as an example. You will need to adjust the DuckieTV Transmission Client settings to suit the requirements of your chosen Transmission Service Provider.    

### Pre requisites:
~~DuckieTV **1.1.5** *or newer*. [Get the latest version at the official download site here](https://schizoduckie.github.io/DuckieTV/)~~    
Dtv **Nightly**. [Get the latest version at the official download site here](https://github.com/DuckieTV/Nightlies/releases/latest)     

### Server Provider Set up
This will obviously depend on the service provider. As an example, the justseed.it service requires you to visit your account options page and check the "Use API?" flag and apply the change. A new API Key will be generated (40-characters in length) and presented to you on the same page.    

Start up **DuckieTV** and
### configure the DuckieTV Transmission Integration.
- Start up DuckieTV and click on the **Settings** Icon    
![](http://i.imgur.com/afhiHFb.png)

- And then click on the **Torrent** button    
![](http://i.imgur.com/LjFRNA6.png)

- Now click on the **Transmission** button    
![](http://i.imgur.com/U1ZSiFB.png)

- Next, click on the **Transmission Integration** button    
![](http://i.imgur.com/IfkYlOA.png)

- Fill in the fields that are required by your Web Server provider. For example, for justseed.it, you need to enter the server *address*, *port* number, the *base path* including the **API key**, and uncheck the *use authorization* checkbox, because the *username* and *password* are not used.    
![](http://i.imgur.com/kyfx4eW.png)

- if you are using the *justseed.it* service, or you find that the progress bar during downloads is not displaying between 0 and 100%, then un-check the *%x100* check box.     
![](http://i.imgur.com/AKDmLpm.png)

- And press the **Test and Save** button    
![](http://i.imgur.com/QLTy9gp.png)

- you are connected!    
![](http://i.imgur.com/yzrzLby.png)
If all went well, you should see a green dot next to the **Transmission Icon** on the left hand side and a **Status: Connected to Transmission API** on the right hand side.    
Please note that being connected is not a guarantee that everything is operational. Some clients have further validation that only occurs during submissions of commands and requests for results.    
### Problems?
Feel free to raise a ticket on **GitHub** [here](https://github.com/SchizoDuckie/DuckieTV/issues/new), or submit a post on **Reddit** [here](https://www.reddit.com/r/duckietv/submit?selftext=true)
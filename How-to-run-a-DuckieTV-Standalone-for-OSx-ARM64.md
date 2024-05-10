### Notice:       
Mac OSx ARM64 is now available as a nightly package, see https://github.com/DuckieTV/Nightlies/releases/latest      
      
The rest of this document is obsolete.
---------------------

As you may know, the DuckieTV standalone pre-build packages that are available from the [Nightly repo](https://github.com/DuckieTV/Nightlies/releases) are built using the official [NWJS](https://github.com/nwjs/nw.js) run time environment, which currently only support [Windows, Linux AMD and OSx (x64 Intel)](https://nwjs.io/downloads/).     
    
What about **osX ARM64** you say?     
Recently NWJS have made available a build for the osX ARM64, starting with NWJS 77.0
However at this time its not possible to provide a DuckieTV package that includes this flavour of NWJS, so you are going to have to build it yourself.

### Pre requisites:
  - NW.js **Mac osX ARM64 SDK**. [Get the latest download here](https://nwjs.io/downloads/)     

  - DuckieTV **Development version**. [Get the latest DuckieTV version at the official download site here](https://github.com/SchizoDuckie/DuckieTV/archive/angular.zip)    

### Extracting the archives
  - Extract the **DuckieTV-angular.zip** archive to your favourite development directory/folder.    
  - and do the same for the __nw*_*-*-*.tar.gz__ archive.    
  - now copy all the files from within the __nw*_*-*-*.tar.gz__ folder to the **DuckieTV-angular** folder.    

### Start up *DuckieTV*
Launch the NW binary and it should start up your Dtv nightly.

***
# ALERT
Some systems are unable to load the scripts contained in **standalone-background.js** fast enough, leading to errors in the DuckieTV startup.    
Symptoms include: 
- the calendar being empty of events,      
- Opening the background log (by right clicking the mouse and selecting the *inspect background page* menu), shows errors such as *Uncaught ReferenceError: CRUD is not defined*,      
- and other assorted errors.      
      
The circumvention is as follows:     
- open the file **standalone-background.js** with a plain text editor and delete the content.
- paste and copy the contents of the following files into the standalone-background file, in the following order, separating each file paste with a semicolon
```javascript
js/vendor/CRUD.js
js/vendor/CRUD.SqliteAdapter.js
js/CRUD.entities.js
js/CRUD.background.bootstrap.js
js/background.js
```
This will be resolved once https://github.com/nwjs/nw.js/issues/5769 is completed.
***
### Problems?
- Sorry, can't help you. I do not have access to a Mac osX ARM64 system. You are on your own.

If you figure out how to run it, and you think this page can be improved, feel free to contribute: https://github.com/SchizoDuckie/DuckieTV/issues/new
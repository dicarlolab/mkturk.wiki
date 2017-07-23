Setting up a dropbox web app is easy and should only take a few minutes of your time.  
Here are the steps for creating a dropbox hosted webpage.  

### 0 - Get a dropbox account if you don't already have one

### 1 - Url & folder creation
You will need to host the html/javascript code on a web service as dropbox no longer hosts web apps (will store html but not load up as a web page). However, all other file storage -- parameters, stimuli, and data -- is handled through dropbox in mkturk_dropbox.js

### 2 - Go to Dropbox Developers
- click "Create your app"
- choose "access all files"
- under redirect uris paste link from above that goes to the .html file (e.g. https://dl.dropboxusercontent.com/spa/k79b8ph6lmcr30d/mkturk/public/mkturk.html)
- also copy app key which will need to be placed in .html for client authorization

### 3 - Create your .html file
- go to "Static Web Apps" in your dropbox and save the .html there (e.g. ~/Dropbox (MIT)/Apps/Static Web Apps/mkturk/public/mkturk.html)
- don't forget to include the appropriate app key that was generated on the Dropbox Developers site
- use the dropbox javascript api v2 if you need to read/write files in your dropbox from within the web app
- see code in this repository for example .html files

### 4 - Enter the URL into a browser and start your web app!

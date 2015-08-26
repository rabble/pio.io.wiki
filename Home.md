Pio.io is a project to create a social media platform built on ipfs. 



## Notes:

IPFS is a file system, so we should write files. 

Each 'blog' or channel can be a directory with a series of files in it, both posts and attachments.

Render the UI in html and react

Need following solution. Maybe a secondary thing to build, let people read single streams first.

use markdown for markup.

Bundled app, browserify node talking to paired go ipfs app.
Perhaps the go app launches an embedded browser for the UI.
Need to have android and ios apps in addition to windows, mac, and linux?

File system:
* user
   * Need encrypted credentials... somehow? stored locally in the app and not on ipfs..
     * oauth against existing services to provide unique names without central server.
   * design pages
   * following information
* posts
   * directory of html files
   * Need to find out if extra info can be attached to the file.
* attachments
   * directory of files


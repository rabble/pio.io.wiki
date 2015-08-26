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
* themes
  * some system where users can pick a visual theme from a list.... some way to create and push out themes.
  * html/css/templates


## Big Problems

### How to structure the posts

The simplest thing is to just make them raw html files. Or markdown / html probably saving both versions. We'll need a viewer for consuming, which can pull in a list of posts and the like. 

### Single user across multiple devices

How do we make it so multiple ipfs nodes (clients / apps) can write to the same directory. How does ipfs manage this? How can it work? a single user needs to be able to use app running on multiple devices so we need to be able to share writing to a node / directory of content. Still big questions about how permissions and the like works. 


### Reader / follower tool to get a timeline view of other's posts


### Bundling the app and the build pipeline

### Server side processing

It occurs to me that just because the clients are running as nodes, doesn't mean there can't be server notes which pull in data from clients over ipfs, modify it, like construct timelines and the like, then push data back out. This could also be used for pushing to notification services to bring users back in. 
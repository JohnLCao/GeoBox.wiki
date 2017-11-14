# New Features
* Private Rooms files only available to selected users
* Rooms(sort of) Sort by hashtags(hashtag filtering to get files in that location only user need)
* Display user radius on map
* User profile in sidebar
* ~Display timing information, user information in sidebar items~
* Update user current location on an interval basis / more frequently
* mutual radius - determined by user input
* clicking on file icon on the map should do some action (download, or open list view and highlight the file, or something else)
* guest detection - guest specific "options"
* Add expiration for documents
* Index documents based on latitude, longitude (?)
* root to map as guest user instead of login page, when guest tries to upload, take to login/signup
* setting panel in sidebar - secret key for rooms?
# Areas to Refactor + Bugs
* ~**_Google cloud storage rather than on our own server_** ISSUE MADE~
* ~User curr_location is in a global variable right now, asking for race conditions ISSUE MADE~
* ~custom markers are kind of hacked together right now.~
* ~App is not great on mobile~
* ~mutual radius calculations - make better ISSUE MADE~
* ~properly handle guest user's location, file fetching. ISSUE MADE~
* ~Moving away from Gmaps4Rails to javascript API (https://developers.google.com/maps/documentation/javascript/) ISSUE MADE~
* cross browser support - currently things work on chrome, but various bugs on other browsers (ie. firefox)
* allow users to upload files with the same name 

# Ideas: 
* Night mode styles change for sidebar and header
* in settings on sidebar - set user radius, set auto update location, set auto update location time interval
* change user marker rather than removing old marker and creating new one, create/remove for file markers.
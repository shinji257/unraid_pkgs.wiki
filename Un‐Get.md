ich777 created a wonderful command line package management tool called un-get.

# Installation of un-get 
Install this package file for un-get.  You can provide the raw link directly on the Unraid user interface where you go to install plugins rather than downloading and pointing to it locally if you wish.

Repository: `https://github.com/ich777/un-get`  
Plugin Download: `https://raw.githubusercontent.com/ich777/un-get/refs/heads/master/un-get.plg`

Once that is installed open a console and make your way to `/boot/config/plugins/un-get` and edit `sources.list`

You want to add this line to the end of the file.  There will already be two entries present for your convenience.  You can leave them or remove/comment them if you wish.  The line is formatted as URL then LABEL so the space is meant to be there.

`https://raw.githubusercontent.com/shinji257/unraid_pkgs/main/slackware64-current/ shinji257`

To comment lines add a `#` at the start of it.
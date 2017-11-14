# Adding a service
A service is a collection of pages. The broad steps in making a new service is like this. These instructions assume that you have already got a working Muttlee installation.

1. 1 Create a new project folder and add it to Subversion. One Subversion can run multiple services.
1. 1 On your Raspberry Pi server adjust the scripts to sync up the new folder.
1. 1 Add a special script to auto copy the pages to a Muttlee compatible format.

## Adding service to Subversion
You first need to create a new Subversion repository to hold these. It is possible to use an existing server and add a service that way. It goes something like this

    sudo svnadmin create /home/pi/repos/digitiser2k

Also need to change ownership so that apache can mess with it

    sudo chown -R www-data:www-data /home/pi/repos
Now you can check it out and start adding pages.
## Syncing pages to Muttlee
The automatic page updating is done by crontab (sudo crontab -e). In the /home/pi folder there is updatePages.sh which checks out the pages from SVN. onair.sh copies and renames the pages to a Muttlee friendly format.

Checkout the new service. If you have it /home/pi/getteletext is a good reference for how to check stuff out and this is how Teefax is checked out.

    svn checkout http://teastop.plus.com/svn/teletext/ ~/teletext
We will make our own so we do

    mkdir ~/digitiser2k
    svn checkout http://teastop.plus.com/svn/digitiser2k/ ~/digitiser2k

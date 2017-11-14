# Adding a service
A service is a collection of pages. The broad steps in making a new service is like this.

1 Create a new project folder and add it to Subversion. One Subversion can run multiple services.
1 On your Raspberry Pi server adjust the scripts to sync up the new folder.
1 Add a special script to auto copy the pages to a Muttlee compatible format.

## Adding service to Subversion
You first need to create a new Subversion repository to hold these. It is possible to use an existing server and add a service that way. It goes something like this

    sudo svnadmin create /home/pi/repos/digitiser2k

Also need to change ownership so that apache can mess with it

    sudo chown -R www-data:www-data /home/pi/repos
Now you can check it out and start adding pages.
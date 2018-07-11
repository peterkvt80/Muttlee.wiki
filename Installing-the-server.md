#Installing the Server

The server works using node.js. It works equally well on Windows or Mac. Just download the package and install it. It can also be installed on Linux. This is how to set node up on a Raspberry Pi.

It requires a Pi2 or Pi3. While a Pi1 could be used, it is more complicated and these instructions will not work.

This is an outline of the steps required to make a server. You'll have to look up exactly how to do these steps.

* Install node
* Install packages

    npm install express --save
    npm install socket.io --save
    npm install request --save
* Make teefax folder
* git pull Muttlee into that folder.
* Add 8080 to your router's application list. This allows clients from outside your network to connect.
* Set the Pi to a static IP
* Create a Teefax CRON job (same as vbit-pi-stream) to update the teletext pages
* Install the onair.sh script, make it executable and run it.
* Install pm2:

     sudo npm install pm2@latest -g
* To start the server go to ~/teefax/Muttlee and type

    pm2 start teletextserver.js
You might also need to do

    pm2 save
  to ensure that the system starts up automatically


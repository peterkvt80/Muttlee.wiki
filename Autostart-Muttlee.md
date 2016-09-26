# Autostarting Muttlee

pm2 is a system that can keep a process running.

    sudo apt-get install npm
    sudo npm install -g pm2

Register pm2 so that it starts automatically
    sudo env PATH=$PATH:/usr/local/bin/pm2 startup linux -u pi
    pm2 save
Edit /etc/init.d/pm2 and change HOME from root to pi

([Start node on a Pi](https://bekti.io/automatically-start-a-node-js-application-on-raspberry-pi/))

To start the teletext server cd to the folder that contains teletextserver.js and type

    pm2 start teletextserver.js 
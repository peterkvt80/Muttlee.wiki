Muttlee creates a lot of logs that will eventually break the system. Install logrotate to prevent this from happening.
The logs are placed in

`~/.pm2/logs/teletextserver-error.log`

`~/.pm2/logs/teletextserver-outcat READ.log`

# Install logrotate
This is described in full in [installing logrotate](https://www.tecmint.com/install-logrotate-to-manage-log-rotation-in-linux/)

`sudo apt update`

`sudo apt install logrotate`

Check that `/etc/logrotate.conf` includes the line `/etc/logrotate.d`.
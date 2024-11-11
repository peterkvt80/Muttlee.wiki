Muttlee creates a lot of logs that will eventually break the system. Install `logrotate` to prevent this from happening. The logs are compressed and stored. They are rotated weekly so you never use more than three weeks of log space.

The logs are placed in

```bash
~/.pm2/logs/teletextserver-error.log
~/.pm2/logs/teletextserver-outcat READ.log
```
To find out how much drive space is being used type `df -h`. `/dev/root` should not be near 100%.

# Install `logrotate`
This is described in full in [installing logrotate](https://www.tecmint.com/install-logrotate-to-manage-log-rotation-in-linux/)

```bash
sudo apt update
sudo apt install logrotate
```

Check that `/etc/logrotate.conf` includes the line `/etc/logrotate.d`.
In the `logrotate.d` folder create a file called `teletextserver.conf` containing this text. In this case my home directory is `/home/peter`.
```
/home/peter/.pm2/logs/* {
    weekly
    rotate 3
    size 10M
    compress
    delaycompress
}
```
Hopefully this will keep the drive usage down.
# So you want to run Muttlee on port 80?
I Run Muttlee through an Apache proxy which maps incoming port 80 to 8080. But maybe you don't want to do this. But when you choose port 80 then PM2 won't start up. The problem is that only root is allowed to open port 80.

The details are on this site:
http://pm2.keymetrics.io/docs/usage/specifics/

or type the relevant two lines in this:

https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps

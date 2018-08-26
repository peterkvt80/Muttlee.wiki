# Secure connection
Disclaimer: Most of this information I Googled while writing this. Because of the way that browsers are locking down vulnerabilities is is increasingly important to install certificates on websites.

This describes how I added (or attempted to add) security to my Raspberry Pi server.

What do you need?

A Raspberry Pi running a webserver. A domain name pointed at this webserver that you want to upgrade to https.

We do the stuff in these links

This is a good overall view

https://sirarsalih.com/2014/05/31/setting-up-a-node-server-and-securing-it-with-ssl-on-raspberrypi/

But we really want to do this one
https://www.techcoil.com/blog/installing-certbot-on-raspbian-stretch-lite-for-obtaining-lets-encrypts-browser-trusted-certificates/

Then we can do this:

https://certbot.eff.org/lets-encrypt/debianstretch-nginx

The idea is to get your email address linked to the website. The certificate is validated by certbot that places a file on your website that can be picked up by the ACM server. Enter your email address, domain name (www.xenoxxx.com). The webroot is the path to the public web folder. /home/pi/teefax/muttlee/public

Copy all of the output. It points to your private key and the renewal details.



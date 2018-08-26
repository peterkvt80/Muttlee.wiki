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

Then we can do this/
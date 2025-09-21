# How to install the teletext services
When setting up Muttlee the teletext services need to be set up.

The URLs and locations for the services are updated by update-teletext-pages.js using the settings in muttlee/config.js. Open this file so that you can see what the configuration should be.

There are two locations for files. The repositories are read into the teletext-services folder, while the actual on air pages are in private/onair. The reason for having two locations is that the onair folder is what is actually going to be displayed and potentially can be edited. The teletext-services has the official repository. If required, the onair folder will be merged back to the teletext-services and pushed back. The onair folder changes the filename to a page number so we don't have to search all the tti files for the page number.

The usual location for these folders are
```
/var/www/teletext-services/...
# and
/var/www/private/onair/...
```
You will also need to install subversion if you are connecting to the teefax server.
```
$ sudo apt install subversion
```
## Example of installing one service
My technique is to run the updater and find and fix the errors until everything is working.

Go to the muttlee folder and run an update, noting any errors.
```
cd ~/muttlee
node update-service-pages.js
```
In this case it says
```
svn: E160013: '/spark-teletext/spark-teletext.git' path not found
```
So I make the folder
```
sudo mkdir /var/www/teletext-services/spark-teletext
```

# Adding a server on github

Github requires an ssh rsa key. Install your private key on the Muttlee server. Go to the teletext page repo and add the public key to it. Check that the authentication works. If it does, then cd to Muttlee's cloned repo and set the remote url of the service.

```
ssh -T git@github.com
cd /var/www/teletext-services/wtf/
git remote set-url origin git@github.com:peterkvt80/service-wiki.git

```
Check that the repo can push and pull. You may need to tidy up conflicts first.

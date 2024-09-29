When Muttlee is updated, it may break in unexpected ways if node.js needs updating. Check that your version is greater than 8.

`node --version`

To update you can do this on Linux.

`npm cache clean -f`

Install the node version manager

`sudo npm install -g n`

Install the latest version of npm.

`sudo n latest`

At the time of writing, the version installed is v16.10.0
# Updating packages
Github will start to complain as packages get outdated.
```
npm update
# and if things need fixing then this will apply any known fixes.
npm audit fix --force
```
# Using Github on a Raspberry Pi
Github is documented very well but I can never remember any of it. 
[My kind of instruction manual](http://rogerdudler.github.io/git-guide/)
On a Raspberry Pi this is what I do. This assumes that Muttlee has already been installed using Git.

Before doing anything, update your local repo.

    git pull origin master

Then when you create something like digitiser2k.html

    git add digitiser2k.html
    git commit -m "New digitiser 2000 service"
    git push origin master

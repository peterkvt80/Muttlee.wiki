# Install Subversion
Hardcore users can use the command line versions of SVN directly but it is much easier using the Windows based TortoiseSVN. TortoiseSVN adds features to Windows Explorer.
# Connecting to the repository
When you connect to the repository you will need the "URL of repository". The main Teefax teletext system is based at http://teastop.plus.com/svn/teletext. If you are using a different service then replace "teletext" with the name of your service.
The system should then sync and tell you the revision number.
# Adding pages to the repo
Use wxTED to create pages. Make sure that you use Presentation->Properties to set the page number. Page numbers are of the form <m><pp><ss> where m is magazine number 1 to 8, pp is a hex number range 00 to EF, ss is subpage 00 to 99. So page 100 is 10000. All files must have a file extension of **.tti**. If multiple pages use the same page number, then only one of the pages will be display.
You'll need a password in order to make changes to the repo so invent a password and send it to me (peterkvt80).
Then just right click on your repo folder and select SVN Update. Then right click again and select SVN Commit. You may need to select the file if it is new. Write in a comment as a record of why the commit was done.

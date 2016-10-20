#onair.sh - Copy Teefax pages to Muttlee

Muttlee relies on the page name to identify which page to load. As Teefax page names are not constrained, this can cause problems such as multiple pages with the same page number. This little script copies files and renames them.

    #!/bin/bash

    # copy all teletext pages from ~/teletext to /var/www/onair
    # Use this once when setting up the onair directory.

    home=/home/pi/
    
    for file in $home/teletext/*.tti*
    do
      mkdir -p /var/www/onair
      page="$(grep -i PN, $file | sed 's/[PN],\([1-8][A-F a-f 0-9][A-F a-f 0-9]\)[0-9\r]*/\1/' | sed -n '1p' | tr '[:upper:]' '[:lower:]')"
      cp "$file" /var/www/onair/$page.tti
      echo "$file => $page.tti"
   done

So how does this work?

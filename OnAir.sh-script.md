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
      cat "$file" | sed 's/\x8d/\x1bM/' > /var/www/onair/$page.tti

      echo "$file => $page.tti"
    done

So how does this work?

We look in all the tti files, extract the page number, create a filename from the page number and copy the file to the next location.

The loop considers each file and performs a grep to see if it has a PN, command in it. The first sed matches the page number in a command like `PN,60000`. It copies the first three digits and skips the rest. 

The second truncates the output to only one line.

Finally the tr converts to lower case to complete the filename in the form p<nnn>.tti

Sadly the system does not cope with the 8 bit form of carriage return. So we convert 0x8d to <esc>M as we write it out.

    cat "$file" | sed 's/\x8d/\x1bM/' > /var/www/onair/$page.tti

The purpose of this assignment was to change the port of my Apache server from its default port (80) to port 8008.

1. Set up Apache to listen on port 8008.
To do this, I went to the Apache configuration file (/etc/httpd/conf/httpd.conf) and changed the Listen config:

![listen](https://github.com/user-attachments/assets/0c830d06-633b-496b-9de6-fa18764e19e9)

This allows my server to listen on my new port, 8008! Now, I need to allow port 8008 through my firewall.

`sudo firewall-cmd --permanent --add-port=8008/tcp`

`sudo firewall-cmd --reload`

`sudo firewall-cmd --list-all`

![firewall](https://github.com/user-attachments/assets/e29e7b86-7264-4ad3-8ace-599de7e3ba09)

Navigating to my home page should work now using port 8008!

To make the page automatically navigate through the desired port, I edited the HTML files, specifically the href URLS, to include the port. Yay!

![new port](https://github.com/user-attachments/assets/2972a62b-545b-46c9-a51c-9c48c87a9148)

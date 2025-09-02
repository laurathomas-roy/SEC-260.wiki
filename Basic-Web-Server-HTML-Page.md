# Basic Web Server/HTML Page

For this assignment, we configured a new user and created a basic web server on our Rocky Linux VM (proxmox!)

> definitions are from the web!

# Important Terms
* wheel: rocky's admin group

# Important Commands
* useradd -m <user>: creates user
* passwd <user>: makes password for specified user
* usermod -aG wheel <user>: add user to wheel group

# Assignment Procedure

### Installing a Simple Rocky OS Web Server

- Create user and password

`sudo useradd -m Laura && sudo passwd Laura`

- Add user to wheel group

`sudo usermod -aG wheel Laura`

- Change root password

- Change system's hostname

`sudo hostnamectl set-hostname Thomas-RoyVM`

- exit!

### Set-up Apache/HTTPD

- run `ip addr` to check I have a non-loopback IPv4 address

- check network connectivity with ping (0% packet loss!)

`ping -c1 google.com`
   
- Install Apache/httpd

`dnf install -y httpd`
   
- Enable HTTP [Daemon](https://en.wikipedia.org/wiki/Daemon_(computing)) to start on boot, start Apache service, check its status

`sudo systemctl enable httpd && sudo systemctl start httpd && sudo systemctl status httpd | grep -i “active”`
   
![httpd running](https://github.com/user-attachments/assets/0a7066b7-5d59-48be-83b7-ce4e5b1ec7e2)

> symlink created & active == working!

- Allow HTTP through firewall, reload firewall config, verify it's open

![firewall](https://github.com/user-attachments/assets/548aa416-e925-48f5-a184-3df28aaa3d17)

### Testing server

- On the web server, [curl](https://en.wikipedia.org/wiki/CURL) it!

`curl -s http://myIP | grep -i "powered by rocky linux"`

![working server](https://github.com/user-attachments/assets/add73ecf-dfb3-4778-bf3b-59c0a8807fd0)

- Install needed packages:

`dnf install -y dnf-plugins-core`

`dnf install -y epel-release`

`dnf config-manager --set-enabled crb`

`dnf update -y`

`dnf install -y lynx`

- Once done, launch Lynx web browser using my IP address

`lynx http://myIP`

- From here, I should see an Apache default test page, via Lynx!

![](https://github.com/user-attachments/assets/50240e34-35f7-447d-8d2b-b62fc9f10dce)

### Creating a HTML Page

- navigate to /var/www/html

`sudo vi index.html`

![html]("https://github.com/user-attachments/assets/b0b6fda9-c3fa-471b-b5cd-5e030d074829")

[VI cheat sheet](https://champlain.instructure.com/courses/2477440/files/362435307/download?wrap=1)

- refresh and enjoy your new web page!

![finished page]("https://github.com/user-attachments/assets/ae587046-763c-4844-934f-299176f4847a")


**This concludes my work for this assignment!**

# Important Notes
- make sure to take snapshots!
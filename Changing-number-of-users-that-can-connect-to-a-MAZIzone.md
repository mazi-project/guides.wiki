By default, 190 users can be enabled to connect to the MAZIzone: DHCP issues this many leases. These leases are issued for 12 hours. In a busy deployment (e.g. at a festival) where people are logging in for a rapid, small interaction such as filling in an entry to the guestbook, you may find you run out of leases and further users are refused access until some of the leases expire.

There are two ways to overcome this problem

(1) Extend number of leases so more people can connect: you can extend the number to 240
(2) Reduce the time period of the leases so some are released and can be reused (e.g. to 2 hours)

To make these changes, you need to SSH into the command line of the MAZIzone using a program like putty. 
Default settings: login in to 10.0.0.1, username pi, password mazizone

Change directory to the configuration file directory
cd /etc/

Open the configuration file (dnsmasq.conf) and make the changes
sudo nano dnsmasq.conf

Line 15 notes: dhcp-range=10.0.0.10,10.0.0.200,255.255.255.0,12h
(1) To change number of leases: currently these are from 10.0.0.10 to 10.0.0.200. You can change .200 to .250 to make 250-10 = 240 leases. Change this number, and save the file (Ctrl O to write the change, Ctrl X to exit the file).

(2) To change the lease time length, in Line 15, change "12h" (12 hours) to the number of hours you wish the leases to be held for. If you think people will only engage with the MAZIzone for a short period of time, you could change this to "2h" for example. Change this number, and save the file (Ctrl O to write the change, Ctrl X to exit the file).


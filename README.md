# Pi-Hole-Documentation
Creating this repo to document my Pi Hole setup on my Ubuntu home server

# Project Summary
Pi Hole is an open source application that provides network wide protection. Instead of installing software on each device within your network, Pi-hole can be installed in one place and provide network protection for your entire network. 

## Pi-hole Benefits
1. Network Wide Protection
   - Covers your whole network without having to install software on each endpoint within your network
2. Block In-App Advertisements
   - Blocks ads in spots that a browser extension cannot reach, for instance mobile apps, smart TVs, and IoT devices.
3. Improve Network Performance
   - Blocking ads and trackers will cause pages to load faster and use less bandwidth since they are not downloaded on any of the pages you are visiting. DNS answers are also cached, meaning repeat lookups are near instant.
4. Monitor and Automate
   - Pi-hole comes with a web interface allowing you to control Pi-hole as well as providing one main location to see your network statistics. Scripting is also possible. A full REST API with built in documentation allows you to automate tasks.
  
# Setup
1. Grabbed the install instructions from the Pi-hole website.
2. Used the manual download command:
   wget -O basic-install.sh https://install.pi-hole.net
   sudo bash basic-install.sh
3. Went through the initial setup then changed the password once I logged in
4. Before routing my test machine through the Pi-hole server, I tested without it to confirm I was receiving ads then after I confirmed I routed my machine to use the Pi-hole server address to receive DNS requests. I then went back to the initial test site and confirmed that the ads were blocked. I also confirmed on the Pi-hole dashboard that these requests were being blocked.
5. After testing was successful, I logged into my router and changed the DNS addresses to be received from my Pi-hole server.
6. Lastly, I tested on another device on my network and confirmed that network wide protection has been successfully enabled

## Adding More Blocked Lists
https://firebog.net/ contains lists for website blocking. The lists that have a check mark next to them are the ones that are generally safe to use and will not interfere with your browsing as much.

Copy the list of domains you want to block from Firebog. Then sign into Pi-hole and go to Lists. From there you can paste the list of domains you pulled from Firebog, either allowing or blocking them. 

However, you will need to run pihole -g on your Pi-hole server in order to update the gravity list. You may also need to restart the DNS resolver (Pi-hole admin site > Settings > System > Scroll to the bottom and select Restart DNS resolver

## Unblocking Domains Per Device
There are a few ways to do this

1. Create a group that will turn completely turn off ad blocking. In the Admin console go to groups then create a group. In my case I created a group called "No Blocking" which will be used to turn off blocking on whatever devices are added to the group.

2. The issue with the first option is that it will allow everything. So instead of allowing everything you can create a group that will just allow what the client needs and then block everything else. You can decide what domains are blocked by going to lists then assigning each address to a group. You can also white list a domain by going to Domains on the side panel than pasting the Domain to be white listed in the Domain bar.

## Chrome Issues
Where it can, Chrome uses DNS over HTTPs which is very secure but it has a downside of not allowing Pi-hole to intercept it.

When Chrome does this depends on how you configured DNS for your machine. If the only DNS server given to your machine is your Pi-hole server, then Chrome will not use DNS over HTTPs. However, if multiple DNS servers were setup and one of them can support HTTPs over DNS, then Chrome will revert to that DNS server. You can turn this off by going to Settings > Privacy and Security > Disable secure DNS. 

To avoid disabling secure DNS, you can replace it with network wide secure DNS with Unbound.

## Setting Up Unbound
Unbound is a self hosted DNS resolved that does lookups directly against the internet's DNS serversm so you do not depend on a public DNS provider such as Google or Cloudflare.

Think of a public resolver as a assistant that you have hired to make calls for you. It is convenient and fast but the assistant knows every number you have requested. With Unbound, you are making those calls yourself using a program on your own machine. It remembers the answers by caching them, so repeat lookups are instant.

Used the install documentation from https://bartonbytes.com/posts/configure-pi-hole-for-dns-over-tls/.
1. I first ran **sudo apt install -y unbound dnsutils** for the initial install
2. Since there were now two DNS servers on the machine using the same port, I pulled the configuration file using this command: **sudo wget https://bartonbytes.com/pihole.txt -O /etc/unbound/unbound.conf.d/pihole.conf**
3. I then restarted Unbound using the following: **sudo systemctl restart unbound** then checked the status with **sudo systemctl status unbound**
4. To ensure that the service starts up automatically, I ran: **sudo systemctl enable unbound**
5. I used dig to check that this was working: **dig @127.0.0.1 google.com -p 5533**
6. Once confirmed it was working, I then needed to tell Pi-hole to use Unbound as the DNS resolver. I enabled this by going to Pi-hole admin then Settings > DNS > Custom DNS Servers and enabled it by typing 127.0.0.1#5533 in the text box as well as disabling the original DNS resolver which was Google.
7. Finally, I checked that it was working by running **dig @127.0.0.1 youtube.com** and confirmed it was working.
   
# Closing Thoughts
I am not going to make any configuration changes on Pi-hole yet and instead am going to monitor for about a week or two to see what changes I will need to implement. 

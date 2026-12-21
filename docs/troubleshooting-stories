# Troubleshooting Story

## Lessons Learned

I have had a few mistake and lesson's learned through my two years of Homelabing.

### 1. Document Your Changes

Document what you do to your network or apps. Over the past two years I have gone months at a time without touching a setting on my Homelab or network. I would change a setting or forget where a setting is then spends way too much time figuring out when something would fail what I changed or where it is. It became painfully obvious that I need to document change as well as overall structure when I implement a new software or hardware.

### 2. Don't Overcomplicate Yourself in the beginning

Don't dive into one piece of software that gives you a bunch of options when there is one that will teach you the basics and be simpler. This happened with my Pterodactyl server hosting app. I tried using Pterodactyl for hosting minecraft game servers but it ended leading me down hours of troubleshooting and watching youtube videos that never helped me solve my problem. I took a couple month break due to alot of other life events happing and came back to a broken Pterodactyl. I decided I would try something else later on that week saw a video about AMP. I looked at its software and found a docker version of it and it had a lot simpler interface as well as simpler networking solution. Looking back I might have just has firewall problems between my Ubiquiti Firewall and misconfiguration with Pterodactyl. I may in the future try to return to Pterodactyl but at the current state I like my AMP app and it runs both my Vintage Story and Minecraft Server well so why change if it works.

### 3. Read Configuring Documents Especially When Working with TLS Certs and DNS


Just the otherday when I was configuring SSL with Nginx and my Jellyfin server to use the https with a domain certificate that I have, I ran into an issue where Nginx wasn't fetching the correct certificate details using Let's Encrypt. It turned out that I didn't read the Nginx set up document correctly and was missing a crucial part for cert was setting up DNS corretly so it could fetch the certificate.

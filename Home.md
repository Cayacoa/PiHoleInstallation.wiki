Welcome to the PiHoleInstallation!

Pi-Hole is a DNS Filter that blocks domains on a list from delivering information to your browser. Pi-Hole works at the network level so whatever domain is on the list will be blocked on all devices connected to your network. 

# How can Pi-Hole help to protect users? 
It can help a network manager for a small business or a family to block any phishing websites, fake ads, malware sites, NFSW (not safe for work) sites, etc. It can also help with the blockage of domains that perform malicious tracking. For more information...Google it. 

# Okay, so, how do I install it on my network? 
Well, first things first, it would be better if you have a second machine such as a Raspberry Pi or any other computer that you may have. You can also use a virtual machine. Preferably use Ubuntu because it will be easier to install it that way nonetheless you could use Windows and install Ubuntu on Powershell. However I'm not doing all of that I'm just going to show you how to install it on Ubuntu which is a pretty straight forward process. 

# Okay, I have Ubuntu Installed, now what? 
Open Terminal and install Curl (package manager) by typing this command and hitting enter:
curl -sSL https://install.pi-hole.net | bash

#Next step:
type this command and hit enter:
curl -sSL https://install.pi-hole.net | bash

# The installation will start downloading and eventually this Window will show up:
![](https://raspberrytips.com/wp-content/uploads/2021/07/pihole-1.jpg)

# Select your upstream DNS:
![](https://raspberrytips.com/wp-content/uploads/2021/07/pihole-2.jpg)

# Install your web interface; You may have some more questions during the installation but just continue with default settings.
![](https://raspberrytips.com/wp-content/uploads/2021/07/pihole-3.jpg)


# When you're done you will see a page similar to this:
![](https://raspberrytips.com/wp-content/uploads/2021/07/pihole-setup.png)

# Static Addresses:
Preferably use the one that your computer is using at the moment. You can know what IP address you currently have by typing: ip addr show on the terminal. Go to settings, networks (depends if you're using Wi-Fi or a network cable) and click the gear icon and go the ipv4 tab and type the current IP, the netmask (if it's a homenetwork it should 255.255.255.0) and the gateway which is the IP of your router. Visual example:
![](https://linuxize.com/post/how-to-configure-static-ip-address-on-ubuntu-20-04/ubuntu-set-static-ip_hu66d0cd0955bb513414f5d8a269177aa9_96264_768x0_resize_q75_lanczos.jpg)

# Router Configuration:
This is the most challenging part since this mostly depends on what your ISP allows and where is the option for your router; most people can just Google it and you will find but if your ISP doesn't allow it you may need to use another Wi-Fi in your household to do this. Find the setting for DNS on your router and change it to Pi-Hole ip address. Once you have done that, the router will route all the DNS requests to your Pi-Hole and your Pi-Hole will start doing the work. 
![image](https://github.com/Cayacoa/PiHoleInstallation/assets/11259811/bc865c9e-c40d-46ea-9cab-8b84dba246c2)

# Finally:
Open a browser and type the IP address for your Pi-Hole and type the password that the last window gave you. You can change the password on the terminal if you prefer, by typing this in Terminal: pihole -a -p you will be prompt for a new password. 

Once you login and Pi-Hole is running for a few days, it should look like this:
![image](https://github.com/Cayacoa/PiHoleInstallation/assets/11259811/ef53a80a-3433-455b-9728-aed73713798f)


# Extra:
If you would like you can add more domains to block by clicking on manage adlists. You can use the following list to block phishing sites, type the address and click on add, then on the left panel, click on tools and click on Update Gravity and the click the blue button that says "Update":
https://phishing.army/download/phishing_army_blocklist_extended.txt
![image](https://github.com/Cayacoa/PiHoleInstallation/assets/11259811/c72f3a84-733f-4877-a353-de636448e017)

![image](https://github.com/Cayacoa/PiHoleInstallation/assets/11259811/5a740c51-2a54-4c7e-b23c-99df5f49860b)

# Lab Summary 
The goal of this lab is to set up and control the heterogeneous server environment using Ansible.
# Useful Commands and Instructions 
When setting up an Ubuntu box, remember to make a separate `.yaml` file for your network configuration, and ensure that the ipv6 value in the default config is set to `false`.  

In the management console, **enable ICMP** (found under "File and Printer Sharing") in Windows Firewall for both the inbound and outbound connections, that way the controller can ping mgmt01. Also, ensure that port 22 is open for ssh on the Linux boxes by using `firewalld`. 
 
Ensure that when using `nmtui` on the CentOS and Rocky boxes, include the domain name at the end when specifying the hostname so that the DNS server records work properly with regards to name resolution. 
 


# Problems and Troubleshooting 
After setting up networking, hostname, DNS, and creating the necessary accounts, I found that I was unable to ping other devices on the network as well as out to the internet. I ran a series of `ping` commands to ensure that the connection issue was total across all other boxes on the network, and consequently, none of the hosts were considered reachable. The `ip a` results showed me that the addresses were applied, and I checked my DNS manager, which was configured with the hostnames and IPs (I confirmed the hostnames on each box). I tried ssh'ing into the controller (after opening port 22 on the controller using the `ufw` command), and all of this was checked after restarting all of the affected boxes. After (too many hours) of troubleshooting, I realized that the virtual network adapter was not properly configured (boxes were connected to the WAN, not the LAN).
# Tech Journal Questions 
N/A
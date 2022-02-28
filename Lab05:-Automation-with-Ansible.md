# Lab Summary 
The goal of this lab is to set up and control the heterogeneous server environment using Ansible.
# Useful Commands and Instructions 
**Work in progress**
# Problems and Troubleshooting 
After setting up networking, hostname, DNS, and creating the necessary accounts, I found that I was unable to ping other devices on the network as well as out to the internet. I ran a series of `ping` commands to ensure that the connection issue was total across all other boxes on the network, and consequently, none of the hosts were considered reachable. The `ip a` results showed me that the addresses were applied, and I checked my DNS manager, which was configured with the hostnames and IPs (I confirmed the hostnames on each box). I tried ssh'ing into the controller (after opening port 22 on the controller using the `ufw` command), and all of this was checked after restarting all of the affected boxes. My current presumption is that the boxes have not been properly domain joined. I cannot install realmd without internet, however, and thus I am searching for an alternative to check the status.
# Tech Journal Questions 
N/A
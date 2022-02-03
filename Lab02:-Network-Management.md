# Lab Summary 
The goal of this lab is to configure SNMP services on the LAN and install a network monitoring server (NMON01-yourname) to host the SNMP service.
# Useful Commands and Instructions 
Through the pfsense GUI, find the dropdown "services" option, and select SNMP. This will bring you to the configuration page. Make sure to enter a community string and enable all the SNMP modules. **Double check that you have selected the checkbox at the top of the configuration page to enable the service**. Ensure you bind the interface to the LAN. 
 
After saving, you can hit the refresh button in the top-right hand corner (if it doesn't show up, ensure you configured SNMP properly). 
 
In Vcenter, connect nmon01 (a new VM) to the LAN network adapter, and power on the machine. Use nmtui to configure the IP, DNS, domain, and hostname. It's not a bad idea to set IPv6 to "Ignore". Add A and PTR records for the IP in AD01 through MGMT01. Back in NMON01, add a root user, set the passwd, and write it down! Save this for later- it is needed when disabling root SSH. Install PuTTY on MGMT01 so that WEB01 and NMON01 can be remotely managed. Follow the bookmarked tutorial on disabling root SSH **after** you create the new sudo user for NMON01.  
 
Install and test SNMP client on NMON01 by entering `sudo yum install net-snmp-utils` and then `snmpwalk -Os -c SYS265 -v2c fw01-parker system`
 
Install a SNMP server on WEB01: `sudo yum install net-snmp-utils net-snmp`. Backup the default snmp config file using `cp` and delete the contents within the original, to replace with the following: 
 
`com2sec myNetwork 10.0.5.0/24 SYS265` 
 
`group myROGroup v2c myNetwork` 
 
`view all included .1 80` (yes that is a one and not an "L")
 
`access myROGroup "" any noauth exact all none none` 
 
use `systemctl` to enable, start, and status the **snmpd** service. 
 
use `firewall-cmd` to allow port 161/udp through the firewall (don't forget permanent flag) 
 
Run `snmpwalk -Os -c SYS265 -v2c web01-parker system`  
 
Install the SNMP service on AD01 (add roles and features in server manager, ensure AD01 is selected), and install SNMP tools on MGMT (similar process, requires a little more digging in "add roles and services") 
 
Right-click on AD01 in server manager and select "PowerShell". This will launch a remote PowerShell session with ADO1 from MGMT01. Here we are going to adjust the firewall rules so that remote management can be used for AD01. Run the following command: `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True` 
 
Right-click on AD01 in server manager again, and this time, select "Computer Management". Click the dropdown arrow for "Services and Applications" on the right side of the window, and select "services". Locate **SNMP Service** and right-click and select "Properties". Change to the "Security" tab at the top of the window. Click the "add.." button for the top window and enter **SYS265** into the box. Add "NMON01-parker" into the lower box, and select "localhost" and then the "remove" button. Click the link in the services window for SNMP Service that says "Restart". 
 
Using MGMT01 on the PuTTY connection to NMON01, query AD01 with the following command: `snmpwalk -Os -c SYS265 -v2c ad01-parker | wc -l`. This should return a large number- the number of lines returned from the SNMP query. Run `snmpwalk` normally, such as was done for fw01-parker and web01-parker, now with ad01-parker.  
 
Now, using web01, we are going to use `tcpdump` to listen on port 161 with some other filters in place, and then run a query on web01 to view the traffic. In web01, run the following: `tcpdump -A -c 10 -i ens192 port 161`. This will start the service listening on port 161 on the ens192 interface. While this is listening, go to NMON01 and re-query for web01 (the `snmpwalk` command). When you return to web01, you should see traffic with the community text string **SYS265** on it!

# Problems and Troubleshooting 
 
I had a few small errors in the config files which prevented me from progressing initially- I forgot to check the enable box when configuring the firewall at first, and I also had to dig around for a while to find the remote PowerShell session, as well as the settings for Computer Management. Once I found those items, and fixed the config issues, the latter portion of the lab made more sense to me.
 
# Tech Journal Questions 
N/A
# Lab Summary 
The goal of this lab is to setup, configure, and understand the aspects of Docker with regards to containerization.
# Useful Commands and Instructions 
`ip addr` will show you the ip address of the machine (make sure you are looking at the correct interface, `lo` is the loopback, in most cases we are looking at ens33 or something similar. 
 
## Setting a static IP: 
Ubuntu uses netplan as its default network manager-- in order to configure the IP address, we will need to `cd` out of the home directory.
`cd /etc/netplan` 

If you run `ls /etc/netplan` you can determine the file name of the config file (it will be a .yaml file). 
 
The next step is to create a backup of the default config file using `cp`.  

`sudo cp /etc/netplan/01-network-manager-all.yaml 01-network-manager-all.yaml.bak` 
**Note that this file name will likely be different, and should be accounted for** 
 
Use a file editor to edit the config file: 
 
`vi /etc/netplan/01-network-manager-all.yaml` 
 
Replace the information within the file with the correct information, configured to fit the network you are working with. Here is a screenshot as an example. ![capture1-02-13-2022](https://user-images.githubusercontent.com/71037439/153767960-e036904b-3e7e-49ff-8429-c2c8fa7a8c3f.png)
 
Save + close the file, and then test the configuration by running the following: `netplan try`. If this is validated by the system, apply the changes with `netplan apply`. Run `ip addr` again to ensure changes were applied. 
 
## To change the hostname of the device: 
 
`sudo hostname` followed with a space by the hostname you would like to apply to the device.  
 
## How to add a named sudo user:
Run the command `adduser` followed by the desired username. You'll be prompted to enter and re-type a password. Write this down somewhere so you don't forget it. There will be a few additional prompts, follow and apply as needed.
 
To add the user to the sudo group, run the command `usermod -aG sudo username`, where "username" is the username of the user.
 
## Installing Docker on Ubuntu 
`sudo apt update` will update existing packages.
 
The following installs some pre-requisites for Docker to run properly: `sudo apt install apt-transport-https ca-certificates curl software-properties-common` (Note that this command needs to be run as the root user) 
 
Add the key to access the docker repository: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -` 
 
Add the docker repository to APT sources: `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"` 
 
`apt-cache policy docker-ce` will ensure that you install from the Docker repo, and not the default Ubuntu repo. 
 
`sudo apt install docker-ce` will install Docker. 
 
`sudo systemctl status docker` can be used to check the status of Docker, it should respond with some variation of "running".  
 
## How to configure Docker so that the Docker command can be run without Sudo (adding a user to the Docker group): 
`sudo usermod -aG docker ${USER}` (`${USER}` should be replaced with the desired username) 
 
`su - ${USER}` will apply the new group membership. 
 
As the desired user, enter `groups` to ensure that they have been added to the docker group. 
 
## Using Docker:
Run `docker version` as the named sudo user to confirm that the user can access Docker properly. 
 
`docker run hello-world` will ensure that the installation works properly. 
 
## Installing Docker Compose:
`sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose` 
(**Note that this version is an older version of Docker Compose, however, versions above 2.0 are not compatible with the configuration applied for Docker as shown above.) 

`sudo chmod +x /usr/local/bin/docker-compose` will set the permissions so that the docker-compose command is executable. 
 
`docker-compose --version` will verify successful installation. 
 
## Using Docker (continued): 
`docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"` will pull an Arch Linux based Docker image, invoke it within a container, and run the command in parenthesis, and then delete the container. 
 
`docker images` will list downloaded images. 
 
`cat /etc/lsb-release` will print out the current version of Ubuntu on the machine. 
 
`echo "Current Kernel is: $(uname -a)"` will print out the current version of the Linux kernel. 
 
`docker run -it archlinux /bin/uname -a` will invoke a container of the stored Ubuntu image and an interactive bash command prompt, print out the kernel being used by the Ubuntu container. 
 
This command will pull the image, app, and dependencies for a python web application: `docker run -d -P training/webapp python app.py` 
 
`docker ps` will list the running processes in Docker. 
 
**Note the internet facing ports being utilized by Docker on the host machine, they need to be allowed through the firewall using the firewalld function.** 
 
## Setting up WordPress in an isolated environment built with Docker containers: 

Make a directory on your Ubuntu machine (I titled mine "WordPress" for simplicity of navigation): `mkdir wordpress` 

`cd` into the directory, and create a the config file: `vi docker-compose.yml`

Use the image below as a reference for creating the config file-- be very mindful of the spacing, and omit the quotation marks surrounding the version number when writing the file.

![capture3-02-13-2022](https://user-images.githubusercontent.com/71037439/153772492-1f1ab0f0-1eb5-44fa-a60c-7880dd785086.png)

After you've saved and quit out of the file, run `docker-compose up -d` to run docker-compose in detached mode, which pulls the necessary docker images and starts the WordPress and database containers. 
 
Pay attention after running this command, there may be some syntax errors associated with the config created just before-- address the issues and try running the command again, if needed. 
 
## Bringing up WordPress in a browser: 
 
As specified in the config file, you will find WordPress running on port 8000. In my case, I browse to **docker01-parker:8000**.
 
If the site doesn't work immediately, be patient while the containers are initialized. Try again a couple minutes later. 
 
You should see a window to select language once you browse to the address, and then a welcome page to configure the site with a title and a account. After the fields are filled out, you can select "Install WordPress" and then you will have your site up and running.
 
# Problems and Troubleshooting 
The primary issue I faced when working on this lab was installing Docker Compose onto my Ubuntu machine-- when I tried to install Docker Compose (based off of the most recent supported version, in this case 2.2.3) it would not register that I had actually installed anything. I did some research on the error, and eventually found that version 2.0 and above has some different compatibility requirements. In response, I tried installing the version provided in the tutorial, as opposed to the one posted on git hub, and that worked properly. Another way around this would have been to change the configuration so that it supported the newer versions, however it appeared that there were still some issues that were being worked out, so I kept it at an earlier version. 
 
I experienced a couple of hiccups when writing the .yml file for WordPress, however, by paying close attention to the errors that were thrown, I was able to fix the syntax errors and get the file to work properly. 

# Tech Journal Questions 
## Differences in network setup and adding a sudo user in Ubuntu versus CentOS
As is shown in the helpful commands section, Ubuntu doesn't use `nmtui` for configuration, and rather uses netplan for configuration. The hostname is setup simply with the `hostname` or `hostnamectl` command. Adding a sudo user in the Ubuntu distro involves using the `usermod -aG sudo username` command, similarly (although not exactly the same) to CentOS.



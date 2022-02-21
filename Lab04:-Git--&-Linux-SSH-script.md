# Lab Summary 
The goal of this lab was to set up and configure Git on a few machines in the virtual environment, and create a script that allows for the creation of users who can login using keys instead of passwords.
# Useful Commands and Instructions 
`git clone` when combined with the URL of your git repository allows you to add the directories and files within GitHub to the machine.  
 
There is another URL, which can be used to authenticate your identity when cloning your repository.  
 
The ssh script (shell) is written using the same syntax as on the command line, which means that any commands typically run manually can be written sequentially. The script itself is run using `./` followed by the file name. 
 
`git add .` will add all modified/created work to be pushed (**under the same commit**). 
 
`git status` will print out the work to be pushed. 
 
`git config` is used to set up information such as the username and email of the GitHub user. This is especially important to run prior to the commit. 

`git commit -m "DESCRIPTION"` is the command used to create a commit description prior to pushing the content to GitHub. 
 
`git push` (when followed by the URL I mentioned earlier for authentication) is used to push content to GitHub. When other machines are in need of update, `git pull` is used to pull from the repository so that the content is updated. 
 
`git checkout .` is an incredibly useful command used to recover recently deleted files. 
 
You can create subdirectories in one line by using the following syntax: `mkdir -p MAIN_DIR/ {SUB_DIR,SUB_DIR}`  
 
`ssh-keygen -t rsa -C "USER"` will generate a key pair- leaving the file default and not including a password will mean that the user, when they have a private key, will be able to ssh in without a password. Ensure that the **public** key is copied over (ends in id_rsa.pub), and **not** the private key.
 

I paid exceptionally close attention to the commands while copying the public key to my GitHub, so as to avoid releasing the private key.
# Problems and Troubleshooting 
While working through the lab, there were a handful of points where I needed to refer to the previous steps to make sure that git information was included, and I had to search through my documentation to find the URL needed for pushing files. The biggest issue faced during the lab was working with the script. The manual entry shown in the lab was not working properly, and as such required some research and troubleshooting in order to work properly. Interestingly enough, I was able to get the script working properly- using the logic in the script I noticed that I had a slightly different syntax, so I applied it in the manual entry, and managed to get the manual test to work properly.
# Tech Journal Questions 
N/A
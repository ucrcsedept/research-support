# Using RSSH to Connect to a Research Server

These steps will go over how to connect to a research server you have recently gained access to using `bolt.cs.ucr.edu` as a jump server. You will be using `rssh` instead of `ssh` to simplify your access.

You should have already received an email from either your PI or systems@cs.ucr.edu informing you that you have gained access to a server.

## Steps to Connect
1. Log in to bolt.cs.ucr.edu with an SSH client, using your CS username and password. If you have already set up your CS username and password, proceed to step 2.  Otherwise, follow these instructions:

In order to access bolt.cs.ucr.edu using an SSH client you will need to authenticate with your CS account, which has the same username as your UCR account (your NetID) but is a completely separate account. If you haven't set a CS password yet or need to reset it, load https://password.cs.ucr.edu/ in a web browser from any UCR network location (including campus Wi-Fi and the UCR VPN) and follow the instructions on that site.

If you need to reset your password and you are not on the campus network, use the information on [this website](https://ucrsupport.service-now.com/ucr_portal?id=kb_article&sys_id=47d747771bf47550f3444158dc4bcbdd&spa=1) to install the GlobalProtect VPN client for your operating system and connect with your UCR NetID and password.

<p align="center">
    <img src="images/bolt.png" alt="Connecting to Bolt">
</p>

2. Once you have logged in to bolt.cs.ucr.edu with your CS account, you can use the rssh command to log in to the server you are requesting access to.  This will log you in to that server with an SSH key that was pre-generated on bolt.

`rssh SERVERNAME`

In the above command, substitute the name of the server you are logging in to for the SERVERNAME variable. You should not be prompted with a password, and be logged in after a Duo authentification.

<p align="center">
    <img src="images/rssh.png" alt="Connecting to a research server via RSSH">
</p>

If there are any issues, contact us at systems@cs.ucr.edu with a description of the issue and a screenshot for troubleshooting purposes.

If you would like to connect to a research server using VSCode, follow the tutorial [here](../rssh-vscode/README.md).
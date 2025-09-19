# Accessing a Research Server with VSCode

Prerequisites: 

- You have access to `bolt.cs.ucr.edu` using `ssh`, and you have access to a research server using `rssh` ([tutorial here](../rssh-shell/README.md))**
- You have Remote - SSH installed on VSCode

<p align="center">
    <img src="images/installremotessh.gif" alt="Installing Remote-SSH Extension">
</p>

This article will go over how to connect to a research server using the Remote - SSH extension in VSCode. [Here](../installation-and-setup/README.md) is the article on how to access a course server using VSCode.

## Steps to Connect

1. Generate an SSH public/private keypair

You will use this keypair to log in to bolt. VS Code will be configured to use it in the second procedure.

If your remote computer is running a version of Linux or MacOS, open a terminal and run the following command. Accept all of the defaults and do not move the files that were generated after you create them. This is important because SSH will look for those files in their default location.

`ssh-keygen -t rsa -b 4096`

If your remote computer is running Windows 11 or an up to date version of Windows 10, you can run a Powershell terminal by pressing (Windows Key + R) which opens the "Run" application, and then type in powershell. After you have done so, you should be able to run run the following command. Accept all of the defaults and do not move the files that were generated after you create them. This is important because SSH will look for those files in their default location.

`ssh-keygen -t rsa -b 4096`

<p align="center">
    <img src="images/generatekey.gif" alt="Using powershell to generate ssh key">
</p>

Note that 

2. Ensure the public key is copied to bolt

In the terminal you have open, run this command to make sure you have a .ssh directory in your account. It is OK if this command fails with a message like "mkdir: cannot create directory '.ssh': File exists":

`ssh USERNAME@bolt.cs.ucr.edu mkdir -m 0700 .ssh`

where `USERNAME` should be replaced with your CS username (usually your UCR NetID) in this and following commands.

Next, copy the ID file over:

`ssh-copy-id USERNAME@bolt.cs.ucr.edu`

3. Verify that your key pair allows you to log into bolt

Once the steps above have been done, you should be able to log in to bolt using the key instead of a password.  You should not receive a password prompt if you run this command:

`ssh USERNAME@bolt.cs.ucr.edu`

If you do receive a password prompt, please review the instructions above and see if any of the commands failed. If this does not help resolve the issue, then email systems@cs.ucr.edu with a screenshot and description of the issue.

4. Copy the key from bolt to the server you want to access

Make sure you are logged in to bolt.  On bolt, run the following command which will copy the public key you generated (and any other public keys you have in `~/.ssh/authorized_keys` on bolt) onto the server.

`rssh-copy-id SERVERNAME`

where `SERVERNAME` is the name of the server that you want to copy them to.

5. Test by accessing the server from your remote computer

On your remote computer, open a terminal (on Windows, a Powershell terminal) and run this command:

`ssh -J USERNAME@bolt.cs.ucr.edu USERNAME@SERVERNAME`

If all of the steps above have been followed successfully, you will be able to log in to the server successfully using the keys that were set up.

If this does not work, please review the instructions above and see if any of the commands failed.  If this does not help resolve the issue, then email systems@cs.ucr.edu with a screenshot and description of the issue.
Configure VS Code to use the keys above

6. Set up your SSH configuration File

Microsoft has good documentation on this. First, run VS Code and then open your SSH configuration file per the information here:
https://code.visualstudio.com/blogs/2019/10/03/remote-ssh-tips-and-tricks#_ssh-configuration-file

Next, edit the file to have the information necessary to connect using bolt as a jump host. Replace `SERVERNAME` and `USERNAME` as in the instructions above:

```
Host bolt
HostName bolt.cs.ucr.edu
User USERNAME

Host SERVERNAME
HostName SERVERNAME
User USERNAME
ProxyCommand ssh -q -W %h:%p bolt
```

For example, a config file for `h5.cs.ucr.edu` for the user `jcand014` would look like this:

```
Host bolt
HostName bolt.cs.ucr.edu
User jcand014

Host h5
HostName h5.cs.ucr.edu
User jcand014
ProxyCommand ssh -q -W %h:%p bolt
```

After doing so, save the file.

Next, you should be able to test that you can log in to both bolt and the server in VS Code.  If this works, all of the steps were done correctly.  If it does not, please review the steps to see what might have gone wrong, and If this does not help, then email systems@cs.ucr.edu with a screenshot and description of the issue.
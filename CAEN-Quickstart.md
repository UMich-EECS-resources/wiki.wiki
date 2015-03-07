# Logging into CAEN remotely
The CAEN environment is the standard for most EECS courses at the University. There are many physical "boxes" in computer labs, but you can also log into CAEN from any computer with an internet connection. While the "VNC" is one option, it is burdened with laggy connections and unreliability. Using SSH is much faster, reliable, and allows you to be more productive. In other words: **SSH is just plain better**. Learn to use it. You'll be glad you did!

## Terminals
You will need some form of SSH client. Below are a few popular options:
* Macs: SSH is available through the built-in terminal. Type ⌘+space to bring up spotlight, then type "terminal".
* PC: 
    * [Cygwin](https://cygwin.com/) will give you a Unix-like environment on Windows. SSH is one of the many packages available for it. Highly recommended if you want access to other Unix tools locally.
    * [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) is another popular client.

**NOTE** Putty has a graphical interface where you specify the connection details. On the other hand, this tutorial will assume you are using a terminal, like the Mac terminal or Cygwin.
## Logging in
In general, the command looks like:  
`ssh username@hostname`  
Note: If you leave out the `username@`, the first thing ssh will ask you is to specify a user.

For UM CAEN:
* username = `<your uniqname>` 
* hostname = `login.engin.umich.edu`

Thus, to log into CAEN, the command will look like:  
`ssh <uniqname>@login.engin.umich.edu`

If all goes well, you will be prompted for your password (your regular UM password). After you type this in, you will be logged into CAEN remotely. That's all there is to it!

Note: If this is the first time you are logging into CAEN from a particular machine, you may see a message saying "authenticity of host .... can't be established...Are you sure you want to continue connecting?" Just type `yes` to add this CAEN to the list of known hosts.

#### Tip: Configure SSH to login with less typing
Typing that long string of username and hostname can get cumbersome. You can configure SSH to log into a remote by specifying a nickname. For example:  
`ssh caen`  
Pretty cool, eh? Here's how to do it:

The path to SSH's configuration file is usually `~/.ssh/config`. If it doesn't already exists, you can create it. Open this file with your favorite editor, and add the following, then save it:

    Host caen  
        HostName login.engin.umich.edu  
        User     your_uniqname

That's it! You can now log in simply by typing `ssh caen`. Use any silly name you like, and you can add more hosts to this list later.

# Transferring Files to CAEN
If you develop your code on your local machine, you will eventually need to transfer it over to CAEN for testing and autograding. There are many ways of doing this, some better than others.

While using `scp` or MFile will certainly get the job done, they can be very cumbersome. What if the project has many source files? What if you forget one? What if you need to do this over and over again?

Enter git. Git is a "revision control system", and is extraordinarily powerful. [Other pages](https://github.com/UMich-EECS-resources/wiki/wiki/Source-Control) on this wiki cover the basics of git. This tutorial will focus on using git as a convenient way to transfer your files.

Advantages to using git:
* Convenience - A simple "push" and "pull" is all it takes to transfer all the relevant files for an entire project
* Code duplication - The workflow suggested in this tutorial will have our code duplicated in 3 places: your local machine, GitHub, and UM CAEN. This basically guarantees that you will have a backup of your code.
* Organization - Even without using git's advanced features, you can annotate changes to your code with simple "commits"
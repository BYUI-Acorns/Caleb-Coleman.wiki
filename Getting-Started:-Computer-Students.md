# Getting the Software

## VSCode

For this walkthrough we will be setting up Git on VS Code. You can download a copy for your OS from their main page [here](https://code.visualstudio.com/). You might want to watch a video or two about VS Code to familiarize yourself it's interface.

After you have VS Code installed, start it and wait for it to open.

On the left hand side of VS Code there is bar with some icons.

![Fig 2](https://i.postimg.cc/c4WB02B8/VSCode1.png)

Click on the extensions icon. It looks like a group of four squares with the forth square approaching the top right corner.

![Fig 3](https://i.postimg.cc/yYTXdjLp/VSCode2.png)

Find the search bar and select it.

![Fig 4](https://i.postimg.cc/Jz43BXgr/VSCode3.png)

Type in "Git History" without the quotes, and install it.

![Fig 5](https://i.postimg.cc/jSgH650z/VSCode4.png)

Next type "Live Server" and install that one also.
**This one will be very helpful for front end development.**

![Fig 6](https://i.postimg.cc/25140Drg/VSCode5.png)

Note: there are a lot of helpful extensions feel free to add what you want.

## XAMPP

XAMPP is probably the greatest application ever! Download the correct installer for your computer [here](https://www.apachefriends.org/index.html). I recommend you install XAMPP to the root directory. For Windows it is "C:/", and Mac/Linux is "/". Keep everything the default during the installation process. After XAMPP is installed start it up. It should look like this.

![XAMPP main](https://i.postimg.cc/6QbMQcpx/xampp-main.png)


## Git

Git is a version control software, keeping a log of all the changes made.

Download the correct version for your computer [here](https://git-scm.com/downloads).
When you are installing Git take note of where it gets installed to, you might need this info to fix an error.

### Windows

Open a new PowerShell/Command Prompt, type "git --version", and hit enter.
You should see something like this

![Git Check](https://i.postimg.cc/t4sWyd2S/PSGit-Check.png)

##### Troubleshooting
*If the error message says something about git not being in the path [try doing this](https://www.answerlookup.com/how-add-git-windows-path-environment-variable).


**If you run into any problem you can't find a fix on google reach out to Mike Heston on the Slack.**


#Configureing Software

##Git

Open XAMPP and click the Explorer button.

![xampp-explorer](https://i.postimg.cc/XvwxYyxB/xampp-explorer.png)

Open the "htdocs" folder, and delete everything inside. You should end up with a folder called "htdocs" that is empty

Open VSCode and select "Project Explorer" from the left side bar.
A side menu should have popped out. In this menu select the on that says "Clone
If you can't find the button shown, go to "File->Close Folder"

![vscode-pe](https://i.postimg.cc/vTQ0jLRt/VSCode-PE.png)

A prompt at the top will ask you for the URL of the repository, and you just type this in and hit enter.
"https://github.com/BYUI-Acorns/Caleb-Coleman.git"

It will then ask you were you would like to save it. Navigate to your "htdocs" folder and select it as the destination.
This will download the project in it's current state.

### Branch Creation
__Don't be scared, big words approaching__
When the repository finishes syncing the project, you will need to create a new branch called your first name.

*Branching means you diverge from the main line of development and continue to do work without messing with the master branch.*

Open VSCode and make sure you have your "htdocs" folder open in it.

Next select the Git icon from the left side bar.

![VSC-git](https://i.postimg.cc/0jzs6JZx/VSCode-Git.png)

Towards the top of the menu that popped out is a button with 3 horizontal dots, click it.
You will then want to select "Checkout to...". Again at the top will be an input box with some options underneath, you want to "Create new branch from...".

The name of this new branch will be your first name in all lower case.
It will then ask you what branch you want to base it off of, and you want to pick "master".

VSCode will then create the new branch and select it as the working branch.

You are now all set up with Git. Using Git will be covered later on.

## XAMPP

Configuring XAMPP will be a little more complicated but I will walk you through it.

**Note: This next part is for back end but front end should still do it to make sure everything works**

Start by launching XAMPP.
It should look like this:

![xampp-main](https://i.postimg.cc/pX1ghTnX/xampp-main.png)

On the left side click the start buttons next to the following
1. Apache
2. MySQL

Let them completely start up (less than 1 minute) then click the stop buttons.

When both are stopped click the "config" button next to "MySQL", and select "my.ini".
(Note: If you get a blank file it means XAMPP doesn't have permission to read/write that file.)

The file that opens should look like this, although yours might not have the colorful text:

![my-ini](https://i.postimg.cc/rwDCsyST/my-ini.png)

Look for a line that says "datadir="path/to/file""

![my-ini-before](https://i.postimg.cc/pXXBNJrp/my-ini-line-before.png)

*The picture was taken from a Windows machine, if you are using a Mac the path might look different.*

You want to change the path to your "databases" folder in htdocs.

![my-ini-done](https://i.postimg.cc/kX1v7RRw/my-ini-line-done.png)

Save this file and close the text editor.

Going back to XAMPP start the two services from before.
When they are running click the "admin" button for MySQL.
A page will open in you browser called "phpMyAdmin".

phpMyAdmin is a database management tool.

If everything worked, on the left hand side you should see a list of databases. Make sure there is a database called "wordpress" listed.

![phpma](https://i.postimg.cc/xT5N2wh2/phpma.png)

Congratulations! You are now all set up.

For the most part, setting up the HTML development environment is just like setting up the robot code. If you have not already done so, please [complete that](/FRC2539/pybot/wiki/Prepare-Your-Computer) up to the "Checkout pybot" section, then return here for specialized instructions. _The [Windows Subsystem for Linux](/FRC2539/pybot/wiki/Windows-WSL-Install) is not well suited to running the HTML dashboard. If you want to use it, make sure you do a Hybrid setup._

### Install Node.js
**Linux**  
Use your package manager to install node.js and npm.

Examples:
> **Arch Linux**  
> `pacman -S npm`
> 
> **Ubuntu Linux**
> ```
> sudo apt-get install npm
> sudo ln -s `which nodejs` /usr/local/bin/node
> ```

**Windows**
1. Visit the [Node.js download page](https://nodejs.org/en/download/)
2. Download the installer for the current LTS release that matches your system architecture. If you do not know your processor type, download the 32-bit version.
3. Run the installer and select the default options
4. Download [Bonjour for Windows](https://support.apple.com/kb/DL999)
5. Run the downloaded installer

**Windows Subsystem for Linux (Hybrid)**  
1. Complete the steps under **Windows** above
2. Open the `bash` shell
3. Install npm  
`sudo apt-get install npm`
4. Ubuntu does not install node.js to the default location, so you need to link it  
```sudo ln -s `which nodejs` /usr/local/bin/node```

> Note: When [[setting up the system|Prepare-Your-Computer#setup-your-environment]], you will need to complete all of the steps for **Everything but Windows Native** and steps 4-7 of **Windows Native**

**Macintosh OS X**
1. Visit the [Node.js download page](https://nodejs.org/en/download/)
2. Download the latest LTS Macintosh installer
3. Open the package and select the default options
4. Visit the [getopt download page](http://rudix.org/packages/getopt.html)
5. Download the getopt package for your version of OS X
6. Open the package
7. Accept the default options

_If an alert appears telling you that the package is blocked because it comes from an unknown developer, open 'Security & Privacy'. At the bottom of the 'General' tab you will see a message about the file being blocked. Click the button labeled 'Open Anyway'_

### Setup Your Environment

**Everything but Windows Native**
1. `cd ~/code`
2. `git clone https://github.com/frc2539/html_dashboard`
3. `cd html_dashboard`
4. `direnv allow`

**Windows Native**
1. Launch 'Git Bash'
2. `cd Documents/code`
3. `git clone https://github.com/frc2539/html_dashboard`
4. Open Powershell or Command Prompt
5. `cd Documents\code\html_dashboard`
6. `npm install nw`
7. `py -m pip install pynetworktables2js`

**Congratulations. Your code repository is completely set up. Now you can [[start the dashboard]].**
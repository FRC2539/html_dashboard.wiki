For the most part, setting up the HTML development environment is just like setting up the robot code. If you have not already done so, please [complete that](/FRC2539/pybot/wiki/Prepare-Your-Computer) up to the "Checkout pybot" section, then return here for specialized instructions. **The [Windows Subsystem for Linux](/FRC2539/pybot/wiki/Windows-WSL-Install) is not well suited to running the HTML dashboard. If you want to use it, make sure you do a Hybrid setup.**

### Install Node.js
**Linux:**  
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

**Macintosh OS X**
1. Visit the [Node.js download page](https://nodejs.org/en/download/)
2. Download the latest LTS Macintosh installer
3. Install the package to your system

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
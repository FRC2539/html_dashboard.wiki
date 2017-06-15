Before beginning the steps below, make sure you have [installed the latest driver station software](https://wpilib.screenstepslive.com/s/4485/m/13810/l/599669-installing-the-frc-2017-update-suite-all-languages)

### Install Python
1. Visit the [Python downloads](https://www.python.org/downloads/windows/) page
2. Download the newest Python 3 release for your processor
3. Run the downloaded installer
4. Click 'Install Now' and wait for the installer to finish

### Install Node.js
1. Visit the [Node.js download page](https://nodejs.org/en/download/)
2. Download the installer for the current LTS release that matches your system architecture. If you do not know your processor type, download the 32-bit version.
3. Run the installer and select the default options

### Install git
1. Visit the [git downloads](https://git-scm.com/download/win) page
2. If the download does not start automatically, click the manual download link
3. Run the downloaded installer
4. Accept all of the default options
5. After installation, uncheck 'View Release Notes', then hit 'Finish'

### Get the HTML Dashboard
1. Launch 'Git Bash'
2. `mkdir Documents/code`
3. `cd Documents/code`
4. `git clone https://github.com/frc2539/html_dashboard`
5. Open Powershell or Command Prompt
6. `cd Documents\code\html_dashboard`
7. `npm install nw`
8. `py -m pip install pynetworktables2js`
9. Copy the output of  
`Get-ChildItem . -Filter run.bat | % { $_.FullName }`

### Integrate with Driver Station
1. Open the Driver Station
2. Click the gear icon on the Driver Station
3. Select "Default" in the 'Dashboard Type' dropdown, if it isn't already.
4. Exit the Driver Station
4. Open Notepad
5. Choose 'Open...' from the 'File' menu
6. Change the filter from 'Text Documents (\*.txt)' to 'All Files (\*.\*)'
7. Open 'C:\Users\Public\Documents\FRC\FRC DS Data Storage.ini'
8. Update the existing `DashboardCmdLine` value with the path you copied in step 9 above, keeping the double quotes
9. Save your changes
10. Restart the Driver Station

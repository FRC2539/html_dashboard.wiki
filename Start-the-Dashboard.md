### Windows Native
1. Start PowerShell or Command Prompt
2. `cd Documents\code\html_dashboard`
3. `./run.ps1`

Or

1. Open the `code` folder in the file browser
2. Double-click on `run.bat`

### Everything Else
1. Open your terminal
2. `cd ~/code/html_dashboard`
3. `./run.sh`

If you are developing, you may wish to run the dashboard in a browser with a complete set of developer tools instead of the node-webkit window. You can do this by passing the `--debug` flag to the `run.sh` script, which will start only the server and leave it running in your console so you can see the connection information.

`./run.sh --debug`

If you don't wish to have the dashboard blocking your console, you can start it with the `--server-only` flag instead. This will start the server without showing any output and immediately return control to the console. You can later stop the running server with the `--kill-server` flag.

```
./run.sh --server-only
# Do some things in the console
./run.sh --kill-server
```

Once the server is running, you can view the dashboard by navigating your browser to http://localhost:2539

If you make changes to the dashboard's code, you do not need to restart the server. Simply refresh the page in your browser to see the updated dashboard.

### Connectivity Troubleshooting
On rare occasion, the html_dashboard will not be able to connect to the robot. This issue can be fixed by following the steps for installation on this website:                                                 
https://learn.adafruit.com/bonjour-zeroconf-networking-for-windows-and-linux/overview
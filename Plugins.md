There are a couple of things that I realized would differ in different environments, so I've included a "plugins" directory for a few options that can be customized further.

### Credentials
I have a friend that uses a privileged account manager for accounts used during incident response, so the major plugin functionality is with the -Credential switch.  By default, using -Credential will just execute the Get-Credential commandlet build into PowerShell to prompt for alternate credentials.

In cases where credentials are stored elsewhere, such as a Privileged Account Manager, you can write a script that interacts with the PAM's API, or whatever else you use, and return a PSCredential object. Name this script Invoke-LiveResponseCredentials.ps1 and place it in the .\Plugins directory.
NOTE: In version 1.2 this is changing to just Credentials.ps1.

Soon I will be adding a Credentials plugin script that queries the Thycotic API and returns a credential object.  All you will need to do with it is replace the URL to your Thycotic instance, if this is the product you use.  If anyone develops other Credentials plugins, I would be happy to add them to the repo.

### GUI
Another plugin that is currently possible is the GUI.  I've created my own GUI to interact with the Invoke-LiveResponse command-line script for those that prefer it.  If you want, you can write your own and replace it in the .\Plugins directory.
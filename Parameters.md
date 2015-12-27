* -ComputerName
  * Type: String Array
  * Description: Use this switch to specify the target computer or computers you wish to perform live response on.
* -Module
  * Type: String Array
  * Description: Use this switch to specify a module, or multiple modules you wish to execute against the target computer(s).
  * Notes: Can write the name with or without the .ps1 extension.
* -ModuleSet
  * Type: String
  * Description: Use this switch to specify a group of modules you wish to execute against the target computer(s).
* -ShowModules
  * Type: Switch
  * Description: Returns a list of available modules along with some metadata, such as if they have a binary dependency (meaning they require an additional executable to be copied to the target computer(s)).
* -ShowModuleSets
  * Type: Switch
  * Description: Returns a list of available module sets, and the modules within them. Module sets are groups of modules, which are defined in the ModuleSets.conf file within the modules directory.
* -Config
  * Type: Switch
  * Description: Use this switch to either display the current saved configurations, or to change the configurations. Current configurations include -SavePath and -ConcurrentJobs.
* -SavePath
  * Type: String
  * Description: Use this switch with the Config switch to set a persistent save path, or use it when executing modules for a one-off save path.
  * Default Value: .\Results
* -ConcurrentJobs
  * Type: Integer
  * Description: Use this switch with the Config switch to set a persistent number of concurrent jobs, or use it when executing modules for a one-off amount of concurrent jobs.
  * Default Value: 3
* -Credential
  * Type: Switch
  * Description: This switch launches the .\Plugins\Invoke-LiveResponseCredentials.ps1 plugin to attain alternate credentials. This is so you can replace the plugin with a script to retrieve credentials from a privileged account manager if necessary.
* -GUI
  * Type: Switch
  * Description: This switch launches the Invoke-LiveResponseGUI.ps1 plugin for those that don't like command-line and prefer a GUI instead.

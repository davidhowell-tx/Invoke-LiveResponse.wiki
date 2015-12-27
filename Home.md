Welcome to the Invoke-LiveResponse wiki!

Invoke-LiveResponse is a modular live incident response tool written in PowerShell.  The purpose of this tool is to provide a method for security professionals to quickly and easily triage a remote Windows host.  Invoke-LiveResponse utilizes Windows Remote Management to execute modules against remote systems and return information.

# Roadmap
## Version 1.0
Initial framework written with GUI plugin.

Set a persistent Save Path:
> Invoke-LiveResponse.ps1 -Config -SavePath C:\LR_Results

Show a list of available modules:
> Invoke-LiveResponse.ps1 -ShowModules

Show a list of available module sets:
> Invoke-LiveResponse.ps1 -ShowModuleSets

## Version 1.1 - Released December 26, 2015
Moved to a Runspace POol for processing of multiple jobs. Each job runs in its own runspace. 
A new configuration option was added to allow the user to specify the number of Concurrent Jobs they would like to run.  This can be set by executing the following command:
> Invoke-LiveResponse.ps1 -Config -ConcurrentJobs <integer>

So far the tool hasn't been tested with a large number of jobs, and may not be well tuned for it. 


## Version 1.2

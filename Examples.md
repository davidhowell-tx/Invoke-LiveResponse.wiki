# Examples

## Configure the default save path
> Invoke-LiveResponse -Config -SavePath \\servername\smbshare\LRResults

## Configure the number of concurrent jobs
> Invoke-LiveResponse -Config -ConcurrentJos 5

## Show available modules
> Invoke-LiveResponse -ShowModules

## Show available module sets (groups of modules)
> Invoke-LiveResponse -ShowModuleSets

* Invoke-LiveResponse -ComputerName Target1, Target2
  * Run the default module set on target computer
* Invoke-LiveResponse -ComputerName Target1, Target2 -ModuleSet MalwareTriage
  * Run the MalwareTriage module set on target computer
* Invoke-LiveResponse -ComputerName Target1, Target2 -Module Get-Processes, Get-Netstat
  * Run the Get-Processes and Get-Netstat modules on target computer
* Invoke-LiveResponse -ComputerName Target1, Target2 -Module Get-Processes.ps1, Get-Netstat -SavePath D:\Results -ConcurrentJobs 2
  * Run Get-Processes and Get-Netstat modules against Target1 and Target2, running both jobs concurrently and saving the results to D:\Results.

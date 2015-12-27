Welcome to the Invoke-LiveResponse wiki!

Invoke-LiveResponse is a modular live incident response tool written in PowerShell.  The purpose of this tool is to provide a method for security professionals to quickly and easily triage a remote Windows host.  Invoke-LiveResponse utilizes Windows Remote Management to execute modules against remote systems and return information.

# Goals
* Provide full GUI functionality for those that dislike command-lines
* Provide full command-line functionality so tasks can be automated
* Provide an easily extensible framework by using modules
* Ability to create logical groups of modules for common tasks
* Ability to perform triage against a remote Windows host without exposing credentials




# Usage
Set a persistent Save Path:
> Invoke-LiveResponse.ps1 -Config -SavePath C:\LR_Results

Show a list of available modules:
> Invoke-LiveResponse.ps1 -ShowModules

Show a list of available module sets:
> Invoke-LiveResponse.ps1 -ShowModuleSets

Execute the "MalwareTriage" Module Set against the local computer
> Invoke-LiveResponse.ps1 -ComputerName localhost -ModuleSet MalwareTriage

# Releases
## Version 1.0
Initial framework written with GUI plugin.

## Version 1.1 - Released December 26, 2015
Moved to a Runspace POol for processing of multiple jobs. Each job runs in its own runspace. 
A new configuration option was added to allow the user to specify the number of Concurrent Jobs they would like to run.  This can be set by executing the following command:
> Invoke-LiveResponse.ps1 -Config -ConcurrentJobs <integer>

So far the tool hasn't been tested with a large number of jobs, and may not be well tuned for it.

# Roadmap
Currently in progress:
Analysis module capability in main framework
Passing arguments to modules

## TO DO LIST
* Add the capability to pass arguments to modules that may require it.
    For example, I'd like to add a module to perform a process memory dump, so I need to be able to pass a process name or process ID to the module.
* Add the ability to execute Analysis modules.
    Analysis modules run after the collection modules have completed and can be used to perform assorted tasks against the results.
* Add a Collection module that runs Rekall to parse memory artifacts
  * connections - list network connections from memory
  * connscan - list network connections from memory, including closed connections still resident in memory and anything trying to hide
  * pslist - list processes contained in the double-linked list of process
  * psscan - list processes revealed by scanning memory for EProcess structures. can include closed processed still resident in memory, or processes that are hiding by removing their links from the double-linked list
  * dlllist - list dll modules loaded by each process
* Add a Collection module that parses the RecentFileCache
* Add a Collection module that parses users' Recent items
* Add a Collection module that parses the MFT
* Add an Analysis module to create a Timeline of events with Time fields
* Add an Analysis module that checks results for MD5 / SHA1 / SHA256 hashes and checks VirusTotal
* Add an Analysis module that compares API queries with RAW queries and looks for differences
    May be helpful for finding rootkits, like a process hiding from the Windows API and found by Rekall to be live in memory.
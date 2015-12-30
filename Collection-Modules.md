Collection modules are standalone PowerShell scripts that return information about a system.  These are the core of the tool.  I've attempted to develop modules that are relatively narrow in scope, rather than create a script that returns a large amount of information about an array of areas. 

For example, rather than a script that returns all forensic information regarding processes that have executed in the past, I prefer to have individual scripts with one parsing prefetch, another parsing the Application Compatibility Cache, etc.


## Available Collection Modules
You can see a list of available collection modules by running Invoke-LiveResponse.ps1 -ShowCollectionModules

### Get-AppCompatCache.ps1

### Get-ArpCache.ps1

### Get-AutorunscFull.ps1

### Get-AutorunscLite.ps1

### Get-DNSCache.ps1

### Get-HostsFileEntries.ps1

### Get-IISLogEntries.ps1

### Get-IISLogListing.ps1

### Get-InstalledPrograms.ps1

### Get-JavaCache.ps1

### Get-LocalAdministrators.ps1

### Get-LocalUserAccounts.ps1

### Get-Netstat.ps1

### Get-PrefetchFull.ps1

### Get-PrefetchLite.ps1

### Get-Processes.ps1

### Get-ProcessMemory.ps1

### Get-ProcessModules.ps1

### Get-PSProfiles.ps1

### Get-ScheduledTasks.ps1

### Get-Services.ps1

### Get-SMBSessions.ps1

### Get-UserAssist.ps1

### Get-WindowsApplicationLog.ps1

### Get-WindowsFirewallLog.ps1

### Get-WindowsSecurityLog.ps1

### Get-WindowsSystemLog.ps1

### Get-WMIEventConsumers.ps1

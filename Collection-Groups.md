Collection groups (in version 1.1, module sets) are logical groups of collection modules that you can configure for common tasks. My thoughts are to have things like, MalwareTriage1stPass, MalwareTriage2ndPass, TriageIISServer, etc.

Collection groups are configured through the CollectionGroups.conf file in the .\CollectionModules directory.  The format is in XML, and I've included one of my own for an example.

Here is a quick look at how to define a Collection Group:

    <ExampleCollectionGroup Description="This is an example">
        <CollectionModule Name="Get-ArpCache.ps1" InputValues="" /> 
        <CollectionModule Name="Get-DNSCache.ps1" InputValues="" />
        <CollectionModule Name="Get-ProcessMemory.ps1" InputValues="conhost.exe null" />
    </ExampleCollectionGroup>

The 3rd collection module entry is to show how to pass variables to modules that require a variable.  Currently the Get-ProcessMemory module isn't released as I'm still testing the impact to target systems when it is run.
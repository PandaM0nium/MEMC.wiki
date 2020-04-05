# Clean ConfigMgr Client Cache

## Method 1 - Create and Deploy Package to collection

Create a Package with the following powershell command to clean client cache

      PowerShell.exe -ExecutionPolicy Bypass -File "<Script UNC location>\Clean-CMClientCache.ps1 -CleanupActions 'Applications, Packages, Updates, Orphaned' -LogginOption 'File, EventLog' -LowDiskSpaceThreshold '100' -ReferencedThreshold '30' -SkipSuperPeer -Debug"

## Method 2 - Run Script against collection(s)

Use Script feature in ConfigMgr to clean client cache

      Create script in ConfigMgr console and import Clean-CMClientCache.ps1 from UNC

      Approve the script

      Deploy the script against a collection

## Method 3 - Create CI/CB and deploy against collection(s)

ConfigMgr CI/CB can be used to clean up client cache

      Create Configuration Item with Clen-CMCLientCache.ps1 content

      Use the script as discovery script and no remediation script is required
      
      Omit 'Host' in -LoggingOption parameter to suppress any console output

      Create Configuration Baseline with above Configuration item 

      




Invoke-DGASoftwareUpdateMaintenance.ps1

# Capability
* Detect if a synchronization is occurring and wait for success before resuming.
* Decline superseded updates.
* Decline updates by a list of titles.
* Decline updates based on external plugin scripts.
* Output a comma-delimited list of declined updates.
* Run the WSUS Cleanup Wizard.
* Initiate a software update synchronization.
* Remove expired and declined updates from software update groups.
* Delete software update groups that have no updates.
* Combine software update groups into yearly groups.
* Set the maximum run time for updates by title.
* Remove unneeded files from the deployment package source folder.
* Update the deployment packages used by ADRs either monthly or yearly.
* Directly call the stored procedures to delete obsolete updates.
* Add crucial indexes that make WSUS run faster overall.
* Delete updates that have been declined from the WSUS database entirely.

Currently this script must be ran on the primary site server as it makes certain queries to WMI classes that only reside there. The user running this is going to need a lot of permissions to a bunch of things and the primary site’s system account is perfect on that front.

The script is designed to be ran between the time your Software Update Point(s) sync updates from Microsoft and when your ADRs run.  This allows the plugin scripts to preemptively decline updates that ADR selection can’t properly filter.  Nothing prevents you from running it any time you like of course.  In fact, if you have not been maintaining updates I recommend running this manually outside of your normal patching cycle first.

# Deployment

## Create a Status Filter rule that triggers based on the update synchronization ending successfully. 

      Create a status rule that runs a commmand when the SMS_WSUS_SYNC_MANAGER component sends a status the message ID 6702 (https://docs.microsoft.com/en-us/configmgr/core/servers/manage/use-alerts-and-the-status-system#to-create-a-status-filter-rule)



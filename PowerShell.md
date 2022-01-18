# PowerShell
***
1. Run POWERSHELL as ADMINISTRATOR 
***
>HOW to Connect to Office 365?

`Install-Module MSOnline`

`import-module msonline`

`Connect-MsolService` 

***
> HOW to show deleted users in 365

`Connect-MsolService` 

`Get-MsolUser -ReturnDeletedUsers`
***
>HOW to show deleted grups in 365

`Install-Module AzureAD`

`Connect-AzureAD`

`Get-AzureADMSDeletedGroup`
***

>How to delete Deleted grup 365

`Connect-AzureAD`

`Remove-AzureADMSDeletedDirectoryObject –Id <objectId>`
***

>How to show deleted mailbox

`Install-Module -Name ExchangeOnlineManagement`

'Connect-ExchangeOnline'

`Get-MailboxDatabase | Get-MailboxStatistics | Where {$_.DisplayName -eq ""} | Format-List DisconnectReason,DisconnectDate`
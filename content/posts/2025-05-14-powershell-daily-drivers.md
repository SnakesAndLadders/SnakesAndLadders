+++
title = "Handy PowerShell Commands"
date = 2025-05-14T00:00:00Z
slug = "2025-05-14-PowerShell-Daily-Drivers"
+++

I use Powershell almost daily for my clients. I support mainly Windows clients and can open a remote shell without having to take over their desktop, so I have made an effort to collect handy commands that I can use frequently.

* * *

## Handy Commands:

```PowerShell
# User Management 
get-localuser 
disable-localuser <name>
query user /server:$SERVER #Show who is currently logged on
Logoff <sessionid>
```
```PowerShell
# Create Local User
$password = Read-Host -AsSecureString
New-LocalUser -Name "LazyUser" -Password $password -FullName "Lazy User" -Description "Test user"
```
```PowerShell
# Change a Password
$Password = Read-Host "Enter the new password" -AsSecureString
$UserAccount = Get-LocalUser -Name "admin"
$UserAccount | Set-LocalUser -Password $Password
```
```PowerShell
# Process Management
get-process <name>
stop-process <name>
```
```PowerShell
# Rename the computer
rename-computer # run this by itself and it wiill prompt for new name
```
```PowerShell
# Get last bootup time
(gcim cim_operatingsystem -comp $computername).LastBootUpTime
```
```PowerShell
# Fix Windows boot entries
bcdedit # get the list
bcdedit /delete {identifier} # delete anything that is not {bootmgr} or c:\Windows\system32\winload.efi
```
```PowerShell
# Disable clipboard sync
New-ItemProperty -Name AllowClipboardHistory -Value 0 -PropertyType DWORD ' -Path HKLM:\SOFTWARE\Policies\Microsoft\Windows\System'
```

## Windows Services

```powershell
# Create a Windows service from an existing exe. 
# Does not work on programs that require a desktop environment
$params = @{
  Name = "TestService"
  BinaryPathName = 'C:\Path\To\file.exe'
  DependsOn = "NetLogon"
  DisplayName = "Test Service"
  StartupType = "Automatic"
  Description = "This is a test service."
}
New-Service @params

# View the service
Get-CimInstance -ClassName Win32_Service -Filter "Name='testservice'"
```

## Generate passwords

You can add this to your Documents\WindowsPowershell\Microsoft.PowerShell_profile.ps1 file (or use `notepad $PROFILE`) to have password generation quick commands:
```Powershell
function genpin($a) {
	$digits = 0..9; 
	$randomDigits = $digits | Get-Random -Count 8; 
	if ($a -eq 1)
	{
		$randomNumber = -join $randomDigits 
		return $randomNumber
	}
	else
	{
	    $randomNumber = -join $randomDigits | Set-Clipboard;Write-Host "Copied to clipboard" -ForegroundColor DarkBlue
	}
}

function genpass($a) {
	Add-Type -AssemblyName System.Web; 
	if ($a -eq 1)
	{
		return  [System.Web.Security.Membership]::GeneratePassword(16, 4) 
	}
	else
	{
	    [System.Web.Security.Membership]::GeneratePassword(16, 4) | Set-Clipboard;Write-Host "Copied to clipboard" -ForegroundColor DarkBlue
	}
}

function genwords {
    [CmdletBinding()]
    param(
        [ValidateRange(3, 12)]
        [int]$Count = 4,

        [string]$Separator = '-'
    )

    $uri = "https://randomapi.dev/api/words?type=any&count=$Count"
    $response = Invoke-RestMethod -Uri $uri -ErrorAction Stop

    $words = @($response.data.word)
    if ($words.Count -ne $Count) {
        throw "Expected $Count words but received $($words.Count)."
    }

    $PW = ($words -join $Separator).ToLowerInvariant()
    $PW | Set-Clipboard;Write-Host "Copied to clipboard" -ForegroundColor DarkBlue
    Return $PW
}

Function genwords {
    Param
    (
        [Parameter(Mandatory=$false)]
        [INT]$NumberofWords = 3
    )
    # $endpoint = "https://randomapi.dev/api/words?type=any&count=4"
    $endpoint = "https://random-word-api.vercel.app/api?words=1"
    # Note, this site no longer works, find a new API.
    $arPW = @()
	$symbols = '~', '!', '@', '#', '$', '%', '^', '&', '*', '(', ')', '_'
    For ($i=0; $i -le $NumberofWords - 1; $i++) {

        Write-Progress `
            -Activity "Generating Password..."`
            -Status "$i of $NumberofWords"`
            -PercentComplete (($i / $NumberofWords)*100)

        $thisword = Invoke-RestMethod -Uri $endpoint
        $arPW += "$($thisword.Substring(0,1).toupper())$($thisword.Substring(1))"
		$arPW += $symbols | Get-Random
    }
    $PW = ($arPW) -join ""
	$PW = $PW.Substring(0,$PW.Length-1)
    $PW | Set-Clipboard;Write-Host "Copied to clipboard" -ForegroundColor DarkBlue
    Return $PW
}
```
Then when you start powershell you can type 'genpass' or 'genpin' and it will copy the password or pin to your clipboard. You can also use 'genwords' to create a [correct-horse-battery-staple](https://xkcd.com/936/) password and put it on your clipboard.  

You can also add these handy items to the bottom of your profile file:
``` powershell
# Get your public IP address
Function myip{
    $IPAddress = (Invoke-WebRequest -uri "http://ifconfig.me/ip").Content
    write-Host "Your Public IP is"$IPAddress -ForegroundColor DarkBlue
}

# Display hello message
myip # If you want to have it displayed every time you open Powershell, otherwise comment out.
Write-Host "Quick Commands: genpin ~ genpass ~ gen365 ~ genwords ~ myip`r`n" -ForegroundColor DarkBlue

```
 
## Show Folder Sizes

```bash
$fso = new-object -com Scripting.FileSystemObject; gci -Directory | select @{l='Size'; e={$fso.GetFolder($_.FullName).Size}},FullName | sort Size -Descending | ft @{l='Size [MB]'; e={'{0:N2}    ' -f ($_.Size / 1MB)}},FullName
```

## Uninstall Software

```powershell
Get-WmiObject -Class Win32_Product | Select-Object -Property Name
$MyApp = Get-WmiObject -Class Win32_Product | Where-Object{$_.Name -eq "WebAdvisor by McAfee"}
$MyApp.Uninstall()
```

```Powershell
# Disable screen timeout
powercfg -change -monitor-timeout-ac 0
```

## Test Outlook

`test-outlookwebservices`

## Remove Windows Defender

`Uninstall-WindowsFeature -Name Windows-Defender`

## Turn off screen timeout

```CMD
powercfg.exe -x -monitor-timeout-ac 0
powercfg.exe -x -disk-timeout-ac 0
powercfg.exe -x -standby-timeout-ac 0
powercfg.exe -x -hibernate-timeout-ac 0
```

## Basic Windows Repair

```Powershell
DISM /Online /Cleanup-Image /CheckHealth
DISM /Online /Cleanup-Image /ScanHealth
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

## Remove users profile and data from machine (works with domain users as well)

```Powershell
Get-CimInstance -ClassName Win32_UserProfile | ? {$_.LocalPath -like "*KathyB*"} | Remove-CimInstance
```

## Show drive free space

```Powershell
Get-WmiObject -Class Win32_Volume -Filter "DriveType = 3" | Select-Object Name, @{Name="Size(GB)";Expression={"{0:N1}" -f($_.Capacity/1gb)}}, @{Name="FreeSpace(GB)";Expression={"{0:N1}" -f($_.freespace/1gb)}}, @{Name="FreeSpacePerCent";Expression={"{0:P0}" -f($_.freespace/$_.capacity)}} | Format-Table -AutoSize

```

## Find and delete a printer

```Powershell
get-printer | Format-Table -AutoSize
remove-Printer -Name ""
Restart-Service -Name spooler -Force

```

## Clear all print queues

```Powershell
cd c:\windows\system32\spool\printers
stop-service -Name spooler -force
rm -force *
start-service -Name spooler

```

## Disable network adapter sleep

`` `Get-NetAdapter | Disable-NetAdapterPowerManagement` ``

---

## Exchange Online

```Powershell
# 1. Install the module from Powershell as Admin:
Install-Module -Name ExchangeOnlineManagement
# 2. From non-admin shell:
Import-Module ExchangeOnlineManagement
# 3. Log in to 365 admin account (must be in a desktop session for this to work)
    # Commands:
# List rules for user:
Get-InboxRule -Mailbox [email address]
# Get details for specific rule use 'RuleIdentity' for ID:
Get-InboxRule -Mailbox [email address] -Identity 2932759504023977985
Remove-InboxRule
Disable-InboxRule
Disable-Mailbox
Enable-Mailbox
Get-MailboxPermission
```

Reset User Password:

```Powershell
Connect-MgGraph
Select-MgProfile -Name beta
$user = user1@example.com
$method = Get-MgUserAuthenticationPasswordMethod -UserId $user
  
Reset-MgUserAuthenticationMethodPassword -UserId $user -RequireChangeOnNextSignIn -AuthenticationMethodId $method.id -NewPassword "zQ7!Ra3MM6ha" 
```

Reset MFA:

```Powershell
<#
.NOTES
  Name: Reset-MgUserMFA
  Author: Merill Fernando - https://github.com/merill
  Source: https://github.com/orgs/msgraph/discussions/55
  Added: Cmdletbinding and installed module check
#>


[CmdletBinding(DefaultParameterSetName="Default")]
param(
  [Parameter(
    Mandatory = $true,
    ParameterSetName  = "userId",
    HelpMessage = "Enter the UserPrincipalName of the user"
  )]
  [string]$userId
)

Function ConnectTo-MgGraph {
    # Check if MS Graph module is installed
    if (-not(Get-InstalledModule -Name Microsoft.Graph.Authentication,Microsoft.Graph.Users)) { 
        Write-Host "Microsoft Graph module not found" -ForegroundColor Black -BackgroundColor Yellow
        $install = Read-Host "Do you want to install the Microsoft Graph Module?"

        if ($install -match "[yY]") {
        Install-Module Microsoft.Graph -Repository PSGallery -Scope CurrentUser -AllowClobber -Force
        }else{
        Write-Host "Microsoft Graph module is required." -ForegroundColor Black -BackgroundColor Yellow
        exit
        } 
    }

    # Connect to Graph
    Write-Host "Connecting to Microsoft Graph" -ForegroundColor Cyan
    Connect-MgGraph  -Scopes "User.Read.all","UserAuthenticationMethod.ReadWrite.All" -NoWelcome
}

function DeleteAuthMethod($uid, $method){
    switch ($method.AdditionalProperties['@odata.type']) {
        '#microsoft.graph.fido2AuthenticationMethod' { 
            Write-Host 'Removing fido2AuthenticationMethod'
            Remove-MgUserAuthenticationFido2Method -UserId $uid -Fido2AuthenticationMethodId $method.Id
        }
        '#microsoft.graph.emailAuthenticationMethod' { 
            Write-Host 'Removing emailAuthenticationMethod'
            Remove-MgUserAuthenticationEmailMethod -UserId $uid -EmailAuthenticationMethodId $method.Id
        }
        '#microsoft.graph.microsoftAuthenticatorAuthenticationMethod' { 
            Write-Host 'Removing microsoftAuthenticatorAuthenticationMethod'
            Remove-MgUserAuthenticationMicrosoftAuthenticatorMethod -UserId $uid -MicrosoftAuthenticatorAuthenticationMethodId $method.Id
        }
        '#microsoft.graph.phoneAuthenticationMethod' { 
            Write-Host 'Removing phoneAuthenticationMethod'
            Remove-MgUserAuthenticationPhoneMethod -UserId $uid -PhoneAuthenticationMethodId $method.Id
        }
        '#microsoft.graph.softwareOathAuthenticationMethod' { 
            Write-Host 'Removing softwareOathAuthenticationMethod'
            Remove-MgUserAuthenticationSoftwareOathMethod -UserId $uid -SoftwareOathAuthenticationMethodId $method.Id
        }
        '#microsoft.graph.temporaryAccessPassAuthenticationMethod' { 
            Write-Host 'Removing temporaryAccessPassAuthenticationMethod'
            Remove-MgUserAuthenticationTemporaryAccessPassMethod -UserId $uid -TemporaryAccessPassAuthenticationMethodId $method.Id
        }
        '#microsoft.graph.windowsHelloForBusinessAuthenticationMethod' { 
            Write-Host 'Removing windowsHelloForBusinessAuthenticationMethod'
            Remove-MgUserAuthenticationWindowsHelloForBusinessMethod -UserId $uid -WindowsHelloForBusinessAuthenticationMethodId $method.Id
        }
        '#microsoft.graph.passwordAuthenticationMethod' { 
            # Password cannot be removed currently
        }        
        Default {
            Write-Host 'This script does not handle removing this auth method type: ' + $method.AdditionalProperties['@odata.type']
        }
    }
    return $? # Return true if no error and false if there is an error
}

# Connect to MSFT Graph
ConnectTo-MgGraph

$methods = Get-MgUserAuthenticationMethod -UserId $userId
# -1 to account for passwordAuthenticationMethod
Write-Host "Found $($methods.Length - 1) auth method(s) for $userId"

$defaultMethod = $null
foreach ($authMethod in $methods) {
    $deleted = DeleteAuthMethod -uid $userId -method $authMethod
    if(!$deleted){
        # We need to use the error to identify and delete the default method.
        $defaultMethod = $authMethod
    }
}

# Graph API does not support reading default method of a user.
# Plus default method can only be deleted when it is the only (last) auth method for a user.
# We need to use the error to identify and delete the default method.
if($null -ne $defaultMethod){
    Write-Host "Removing default auth method"
    $result = DeleteAuthMethod -uid $userId -method $defaultMethod
}

Write-Host "Re-checking auth methods..."
$methods = Get-MgUserAuthenticationMethod -UserId $userId

# -1 to account for passwordAuthenticationMethod
Write-Host "Found $($methods.Length - 1) auth method(s) for $userId"
```

After you are done make sure to run:

`Disconnect-ExchangeOnline`

--- 

## [Winget](https://winget.run/)

Winget is probably the handiest way to install

Here is a quick example. Normally you can simply run          ` winget install [package] `          but when you are logging in as a system account you may have to use this one-liner instead.

```powershell
$install = "Adobe.Acrobat.Reader.64-bit"; $wingetdir = (Resolve-Path "C:\Program Files\WindowsApps\Microsoft.DesktopAppInstaller_*_x64__8wekyb3d8bbwe" | Sort-Object -Property Path | Select-Object -Last 1); cd $wingetdir; .\winget.exe install -e --id $install --silent --accept-package-agreements --accept-source-agreements --scope machine
```

## Winget Script Install List

You can also automate the installation of multiple packages with a script like this

```powershell
#Install New apps
    $apps = @(
        @{name = "Microsoft.AzureCLI" }, 
        @{name = "Microsoft.PowerShell" }, 
        @{name = "Microsoft.VisualStudioCode" }, 
        @{name = "Microsoft.WindowsTerminal"; source = "msstore" }, 
        @{name = "Microsoft.PowerToys" }, 
        @{name = "Git.Git" }, 
        @{name = "Docker.DockerDesktop" },
        @{name = "Microsoft.dotnet" },
        @{name = "Notepad++.Notepad++" },
        @{name = "Joplin.Joplin" },
        @{name = "VideoLAN.VLC" },
        @{name = "AgileBits.1Password" },
        @{name = "Doist.Todoist" },
        @{name = "ZeroTier.ZeroTierOne" },
        @{name = "magic-wormhole.magic-wormhole" },
        @{name = "Canonical.Ubuntu.2204" },
        @{name = "GNU.nano" },
        @{name = "GitHub.cli" }
    );
    Foreach ($app in $apps) {
        #check if the app is already installed
        $listApp = winget list --exact -q $app.name
        if (![String]::Join("", $listApp).Contains($app.name)) {
            Write-host "Installing:" $app.name
            if ($app.source -ne $null) {
                winget install --exact --silent $app.name --source $app.source --accept-package-agreements
            }
            else {
                winget install --exact --silent $app.name --accept-package-agreements 
            }
        }
        else {
            Write-host "Skipping Install of " $app.name
        }
    }
```

Run the script, or you can add it as a gist and run it remotely! Feel free to use this one if you like, or copy my gist and make it your own.

```
 PowerShell -NoProfile -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://gist.githubusercontent.com/SnakesAndLadders/07569d4760d2857dfdc8fba6e032b382/raw'))"
```

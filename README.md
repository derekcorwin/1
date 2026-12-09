# The basics

## Config Changes

### High Performance Power Plan

```
$powerPlan = Get-WmiObject -Namespace root\cimv2\power -Class Win32_PowerPlan -Filter "ElementName = 'High Performance'"; $powerPlan.Activate(); tzutil /s 'Central Standard Time'
```
### Central Time Zone

```
tzutil /s 'Central Standard Time'
```

## Choco installs

### Choco
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
### Baseline Programs (I want this on every Computer)

```
choco install 7zip notepadplusplus -y
```

### Web Browsers

```
choco install googlechrome firefox /RemoveDistrubtionDir  microsoft-edge -y
```
### Programs
```
choco install adobereader -y
choco install dropbox -y
```

```
choco install office365homepremium -y
```

### SO
```
Invoke-Command -ScriptBlock { param ($url,$policyCategoryId,$installerArgs) $fileName=Split-Path -Path "$url" -Leaf; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; invoke-WebRequest -Uri "$url" -Outfile "$fileName"; Start-Process -Wait -FilePath msiexec -ArgumentList /i,$fileName,/qn,LicenseAccepted=YES,POLICY_CATEGORY_ID=$policyCategoryId,INSTALL_ARGS="$installerArgs",/L*V,installation.log ; } -ArgumentList "https://superops-wininstaller-prod.s3.us-east-2.amazonaws.com/agent/7124162056648228864/1I4JCOJDEXYPS_RIT3U0CXONWG_windows_x64.msi","-1","url=https://superops-wininstaller-prod.s3.us-east-2.amazonaws.com/agent/7124162056648228864/1I4JCOJDEXYPS_RIT3U0CXONWG_windows_x64.msi:sourceInstall=silent:technicianId=7124162061735919616"
```
### Git SC
```
https://remote.derekcorwin.com/Bin/ScreenConnect.ClientSetup.exe?e=Access&y=Guest&c=github&c=&c=&c=&c=&c=&c=&c=
```

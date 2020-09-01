> WIP: This document is work-in-progress

## Host information:

- **Provider**: [packet.net](http://packet.net)
- **Access**: See `cncf-gh-runner-windows` note in [LastPass](http://lastpass.com/)

## Installation

In a new Administrator Powershell terminal:
```powershell
# Install chocolately (https://chocolatey.org/install)
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))

# Exit and start a new terminal to load chocolately
Exit
```

In a new Administrator Powershell terminal:
```powershell
# Install dependencies
choco docker-desktop install git make cygwin golang -y

# Note: for Windows 2016, use `choco install docker-desktop --version=2.0.0.3`

# Disable automatic CRLF
git config --global core.autocrlf false

# Add cygwin binaries path
[Environment]::SetEnvironmentVariable("PATH", "$ENV:PATH;C:\tools\cygwin\bin", "USER")

# Set up Github Actions Runner Process
Set-Variable -Name REPO -Value pack
mkdir \actions-runners\$REPO; cd \actions-runners\$REPO
curl.exe -Lo actions-runner-win-x64-2.168.0.zip https://github.com/actions/runner/releases/download/v2.168.0/actions-runner-win-x64-2.168.0.zip
Expand-Archive $PWD/actions-runner-win-x64-2.168.0.zip

# Install Hyper-V for Docker
Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
```

- Install
    - On Windows 2016, `choco install docker-desktop --version=2.0.0.3`
    - On Windows 2019, `choco install docker-desktop`
- Enable Hyper-V:
    - `Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart`\
        _NOTE: This will restart the machine._
- Enable C: drive sharing for volume mounting:
    - On Windows 2016, `Docker Desktop` -> Right click **Settings** -> **Shared Drives** -> Check **C**
    - On Windows 2019, `Docker Desktop` -> Right click **Settings** -> **Resources** -> **File Sharing** -> Check **C**
      - For WCOW, this isn't an option

### Other dependencies

- Git
    - Install: `choco install git`
    - Disable automatic CRLF: `git config --global core.autocrlf false`
- Make
    - Install: `choco install make`
- Cygwin
    - Install: `choco install cygwin`
    - Add to path: `[Environment]::SetEnvironmentVariable("PATH", "$ENV:PATH;C:\tools\cygwin\bin", "USER")`

### GitHub Runner

> IMPORTANT:
> Each runner is specific to only one git repository. To reuse the same VM, you must run a service per repo. Convention is to install each runner in a directory named after the repo. eg. `\actions-runners\pack\`


- Install via `PowerShell` running as Administrator:
    ```powershell
    # set repo
    Set-Variable -Name REPO -Value {{REPLACE-WITH-REPO-NAME}}
    
    # create and go to runner directory
    mkdir \actions-runners\$REPO; cd \actions-runners\$REPO

    # enable newer TLS protocols
    [Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls"

    # download installer
    Invoke-WebRequest -Uri https://github.com/actions/runner/releases/download/v2.168.0/actions-runner-win-x64-2.168.0.zip -OutFile actions-runner-win-x64-2.168.0.zip

    # extract installer
    Add-Type -AssemblyName System.IO.Compression.FileSystem; [System.IO.Compression.ZipFile]::ExtractToDirectory("$PWD/actions-runner-win-x64-2.168.0.zip", "$PWD")
    ```
- Configure:
    - In a browser, go to `https://github.com/buildpacks/{{REPO}}/settings/actions`
    - Click **Add Runner**
    - Run **configure** step in `PowerShell`
       - Set `name` to the hostname of the worker
       - Set Y when asked to run as Service
           - When asked what user to run the service as, open another terminal and type `whoami`, that's the value you want to use
       - Leave other options as their default
    - Add appropriate [labels](#labels)

### Labels

These labels should be added to runners that then may be refrered to by the GitHub workflows:

- `wcow` - Docker configured with Windows Containers on Windows

Example usage:

```yaml
jobs:
  test:
    runs-on: [self-hosted, windows, wcow]
```

### WCOW

In addition to the steps described above, we'll need to configure the docker daemon for local registries:

1. Get the runner's internal IP address (it should start with `10.`):
   ```
   (Get-NetIPAddress -InterfaceAlias bond0 -AddressFamily IPv4)[1].IPAddress
   ```

1. Update `c:\windows\system32\drivers\etc\hosts` (if using Notepad, open Notepad as Admin first):
   1. Copy the entries for `host.docker.internal` and `gateway.docker.internal` and change the IP addresses to that of step #1
   1. Comment out the old entries for `host.docker.internal` and `gateway.docker.internal`

1. In Docker settings, add `"10.0.0.0/8"` to the `insecure-registries` list (Docker should restart after applying).

## Maintenance

If tests begin to fail for Docker-related issues, try the following:

 - Restart Docker (use taskbar icon, not command line)
 - Double check that `c:\windows\system32\drivers\etc\hosts` entries for `host.docker.internal` and `gateway.docker.internal` are correct (a Docker update or restart may overwrite changes)
 - Restart runner service: `Restart-Service "actions.runner*`
 - Restart runner machine
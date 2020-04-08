## Host information:

- **Provider**: [packet.net](http://packet.net)
- **Access**: See `cncf-gh-runner-windows` note in [LastPass](http://lastpass.com/)
- **OS version**: Windows 2016

## Installation

### Docker
- Follow [instructions](https://docs.docker.com/toolbox/toolbox_install_windows/) to install [DockerToolbox-19.03.1.exe](https://github.com/docker/toolbox/releases/tag/v19.03.1)

### Make
- Using [chocolatey](https://chocolatey.org/install) install Make: `choco install make`

### GitHub Runner

> IMPORTANT:
> - As of 04/08/2020, using the installer to install it as a service fails. Answer `no` when asked and follow the instructions below to manually run it as a service.
> - Each runner is specific to only one git repository. To reuse the same VM, you must run a service per repo.
>     - Convention is to install each runner in a directory named after the repo. eg. `~\actions-runners\pack\`


- Install via `PowerShell`:
    ```powershell
    # set repo
    Set-Variable -Name REPO -Value {{REPLACE-WITH-REPO}}
    
    # create runner directory
    mkdir actions-runners\$REPO

    # change directory to runner directory
    cd actions-runners\$REPO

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
       - Set `name` to the hostname of the worker, leave other options as their default

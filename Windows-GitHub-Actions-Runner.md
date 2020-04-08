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

- Follow [instructions](https://help.github.com/en/actions/hosting-your-own-runners/adding-self-hosted-runners) to install a `Windows`, `X64` runner under `~\actions-runners\{{REPO}}`
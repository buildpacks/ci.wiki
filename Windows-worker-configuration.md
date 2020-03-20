As of 3/18/20, the Windows worker in Concourse is provisioned by packet.net
* The credentials are available in LastPass (search for cncf-windows-concourse-worker)
* It is running Windows Server 2016

### Steps for setting up a new worker

#### Install Docker Desktop
* https://docs.docker.com/docker-for-windows/release-notes/#docker-community-edition-2000-win81-2018-12-07
  * Note, later versions of docker may not be compatible with the OS (2.2.0.4 fails with error: "Docker Desktop requires Windows 10 Pro or Enterprise version 15063 to run.")
* Docker Desktop -> Right click -> Settings -> Shared Drives -> C (enter password if required and apply)
#### Register with Concourse
* `mkdir C:\concourse`
* Copy the [concourse binary](https://github.com/concourse/concourse/releases/download/v5.8.0/concourse-5.8.0-windows-amd64.zip), worker private key, and TSA public key into the directory
* `cd C:\concourse`
* `.\concourse.exe worker --work-dir C:\concourse --tsa-worker-private-key .\tsa-worker-private-key --tsa-public-key .\tsa-public-key.pub --tsa-host <TSA_HOST_IP>:2222 --tag windows`
#### Install Go
* Download `go1.X.windows-amd64.zip`
* `Expand-Archive go1.X.windows-amd64.zip -DestinationPath C:\`
* Update system path to include `C:\go\bin`

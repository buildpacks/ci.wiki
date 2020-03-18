As of 3/18/20, the Windows worker in Concourse is provisioned by packet.net
* The credentials are available in LastPass (search for cncf-windows-concourse-worker)
* It is running Windows Server 2016

This version of docker is installed: https://docs.docker.com/docker-for-windows/release-notes/#docker-community-edition-2000-win81-2018-12-07
* Later versions of docker may not be compatible with the OS (2.2.0.4 fails with error: "Docker Desktop requires Windows 10 Pro or Enterprise version 15063 to run.")

To register the worker with Concourse:
* `cd C:\concourse`
* `.\concourse_windows_amd64.exe worker --work-dir c:\concourse --tsa-worker-private-key .\tsa-worker-private-key --tsa-public-key .\tsa-public-key.pub --tsa-host <TSA_HOST_IP>:2222 --tag windows`

If you need to re-register the worker, make sure you run `fly -t buildpacksio prune-worker -w windows` first!
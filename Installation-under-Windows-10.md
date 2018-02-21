7 steps to get PIA up and running
=

Prerequisites
-
1. Get and install [Docker](https://store.docker.com/editions/community/docker-ce-desktop-windows) onto your machine. See [here](https://docs.docker.com/docker-for-windows/) for the installation of Docker.
2. Download [pia-docker](https://github.com/kosmas58/pia-docker) by pressing `Clone or download` button and unzip it. ![clone and download](https://www.infragistics.com/community/cfs-filesystemfile.ashx/__key/CommunityServer.Blogs.Components.WeblogFiles/dhananjay_5F00_kumar.visualstudiogithib/0285.img3.png)
3. Get and install [Git for Windows](https://git-scm.com/download/win).

Run the full app through Docker-Compose for production
-

4. Fill the environment variables in `docker-compose.yml`
5. Open PowerShell and switch to the `pia-docker` directory
6. Run the containers by typing `docker-compose up` into PowerShell
7. Access the website with `localhost:8080` or `yourdomain.net:8080` from your browser

Your done!


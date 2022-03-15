# How to Sync two Plex Servers
This guide will show you how to sync TV-show and Movie progress between two servers using Trakt.
## Prerequisites
- A Computer
- A Trakt Account
- Two Plex Servers
- A Plex account

## Steps
1. Install Docker
	a) Windows: Docker Desktop
	b) Linux: ``curl -fsSL get.docker.com | bash``
2. Run First Sync: `docker run -it ghcr.io/taxel/plextraktsync`
3. Follow the steps that it makes you go through and select the **server that you want to move from
4. Let it finish syncing
5. Execute `docker ps -a`
6. Find the name of the container that just stopped. Name should look like this: `8c31ec3dfd0b   ghcr.io/taxel/plextraktsync   "python -m plextrakt…"   About a minute ago   Exited (0) 36 seconds ago                 pedantic_edison` Here `pedantic_edison` is the name. Use this is the next command.
7. `docker start -at [container name]` And select the other server this time. After this is done the sync should be done.
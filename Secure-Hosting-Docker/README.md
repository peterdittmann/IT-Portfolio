# Hosting Foundry VTT with Docker and Cloudflare Tunnel

I wanted to host my own Foundry VTT application with persistent data and authenticated remote access without configuring direct router port forwarding. This is a personal self-hosting project.

## Environment

| Component | Configuration |
|---|---|
| Host | Ubuntu Linux |
| Application | Foundry VTT in Docker |
| Local access | `127.0.0.1:30000` |
| Remote access | Cloudflare Tunnel and Cloudflare Access |
| Host data | `/mnt/ssd-storage/foundry/data` |
| Container data | `/data` |

```text
Remote client -> Cloudflare Access / Tunnel -> Foundry VTT (port 30000)
Host data directory -> Docker bind mount -> /data
```

## Deployment and local access

I deployed the container, configured port 30000 and checked its running state. Initially `127.0.0.1` did not load the application because the browser was using default HTTP port 80. Using `127.0.0.1:30000` worked.

![Running container](screenshots/project2-docker-ps.png)

*Running container*

![Local application access](screenshots/project2-local-access.png)

*Local application access*

## Persistent data

I inspected the Docker bind mount and checked the host directory. It contained `Backups`, `Config`, `Data`, `Logs` and `container_cache`. The mount separates application data from the container filesystem.

![Bind mount configuration](screenshots/project2-docker-mount.png)

*Bind mount configuration*

![Host data directory](screenshots/project2-host-data-directory.png)

*Host data directory*

## Remote access

I configured Cloudflare Tunnel to route the public subdomain to the local service and applied Cloudflare Access authentication. I verified remote application access and observed the authentication screen.

![Tunnel configuration](screenshots/project2-cloudflare-tunnel.png)

*Tunnel configuration*

![Access authentication](screenshots/project2-auth-screen.png)

*Access authentication*

![Remote application access](screenshots/project2-subdomain-access.png)

*Remote application access*

## Restart verification

I configured automatic restart behaviour and restarted the container. Local and remote access worked afterwards, and the host data remained accessible. A full host reboot, container recreation and backup restore are not separately demonstrated by this test.

![Post-restart application check](screenshots/project2-post-restart.png)

*Post-restart application check*

## What I learned

I can separate an application failure from a port-selection problem by checking the container and testing the correct local endpoint first. Persistent storage and restart behaviour need their own checks. A bind mount is not a backup, and an authentication screen alone does not establish complete security.

[Back to portfolio](../README.md)

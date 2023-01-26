## Access the Web Container
- **root**: `docker exec -i -t [container-name] bash`
- **dev**: `docker exec -i -t  -u dev [container-name] bash`

> or for `zsh`

- **root**: `docker exec -i -t [container-name] zsh`
- **dev**: `docker exec -i -t  -u dev [container-name] zsh`

- - - -

## Login to Web Container Using SFTP Client
First, un-comment the port mapped to `2222:22` in the `docker-compose.yml` file. This is currently commented out for security reasons. 

If using default settings the login for SFTP is the following:

> - **host:** `127.0.0.1`
> - **port:** `2222`
> - **user:** `root`
> - **passsword:** `tugboat_web_root`

> - **host:** `127.0.0.1`
> - **port:** `2222`
> - **user:** `dev`
> - **passsword:** `tugboat_web_dev`

> **!NOTE!** If you are having any issues logging in first confirm your hostkey by directly running ssh from a terminal `ssh -p2222 dev@127.0.0.1`. If that still doesn't work log directly into the container and start and stop ssh `service ssh restart`

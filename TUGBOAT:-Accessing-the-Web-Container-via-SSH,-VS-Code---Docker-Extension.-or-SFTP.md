## Direct Access the Web Container
- **root**: `docker exec -i -t [container-name] bash`
- **dev**: `docker exec -i -t  -u dev [container-name] bash`

> or for `zsh`

- **root**: `docker exec -i -t [container-name] zsh`
- **dev**: `docker exec -i -t  -u dev [container-name] zsh`

- - - -

## Access the Web Container via the [Docker Extension for VS Code](https://code.visualstudio.com/docs/containers/overview)

1. Using VS Code, download the official Docker Extension by Microsoft.
2. While your Docker ENV is running, click the Menu Item in the left Sidebar of VS Code
3. Under "Containers", find the web container (` _web`) is in the name of the container.
4. Right-click the conatiner and select "Attach to Shell"
5. The Terminal in VS Code will now be logged into the Web container allowing you to access commands like (npm, wp, node, gulp, etc)

Video Walkthrough: 
[![Watch the video](https://user-images.githubusercontent.com/1811675/215571111-7d4de771-1214-49dc-a7cf-fc52d0e8d74c.png)](https://user-images.githubusercontent.com/1811675/215570815-32df8cae-93b6-4aaf-8957-c31462761ca5.mp4)





- - - -

## Login to Web Container Using SFTP Client (Not recommended)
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

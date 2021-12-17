If you are running into ownership permission issues while using TUGBOAT, you can quickly fix them by running the following script

`docker exec -it [web-container-name] chown -R www-data:www-data /var/www/html/`


This will access the web container, run the `chown` command to update the web container's ownership permissions to default Apache user, and exit.

> Note: If you set the `WEB_ROOT` to a custom value in the [.env](https://github.com/bryanlittlefield/TUGBOAT/blob/stable/.env#L26) file, make sure to change `/var/www/html` to match in the script above.



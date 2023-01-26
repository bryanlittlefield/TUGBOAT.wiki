**Run the following command on your Docker host after the TUGBOAT has been built and running**
> Note: This does not work on a local machine. It is encouraged to build TUGBOAT remotely in the cloud ☁️  😎 


```
docker exec -it {PROJECT_NAME}_web sh /usr/local/bin/tugboat-cert/certbot.sh && docker kill --signal='USR1' {PROJECT_NAME}_web
```

**Confirm your CERT is ready by going to the {SERVER_NAME} domain set in the .env file**

****

*Make sure your `SERVER_NAME` is set in your .env file, `INCLUDE_HTPASSWD=false`, and the `SSL_CERT_TYPE=` is set to `CERTBOT`*

_These Instruction are also located in `/etc/ssl/ssl-instructions.txt` on your webserver for future reference._
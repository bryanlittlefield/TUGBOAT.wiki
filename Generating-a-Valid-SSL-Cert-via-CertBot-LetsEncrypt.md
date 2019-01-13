**Run the following command on your Docker host after the TUGBOAT has been built and running**
```
docker exec -it {PROJECT_NAME}_web sh /usr/local/bin/tugboat-cert/certbot.sh && docker kill --signal='USR1' {PROJECT_NAME}
```

**Confirm your CERT is ready by going to the {SERVER_NAME} domain set in the .env file**

****

*Make sure your `SERVER_NAME` is set in your .env file and the `SSL_CERT_TYPE=` is set to `CERTBOT`*

_These Instruction are also located in `/etc/ssl/ssl-instructions.txt` on your webserver for future reference._
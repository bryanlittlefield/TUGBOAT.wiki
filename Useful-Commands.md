
- List Running Services: `docker exec -i -t [web-container-name] chkconfig`
- Check Groups: `docker exec -i -t [web-container-name] groups`
- List Installed PHP Extensions : `docker exec -i -t [web-container-name] php –me`
- Update Container Permission to default Apache user: `docker exec -it [web-container-name] chown -R www-data:www-data /var/www/html/`
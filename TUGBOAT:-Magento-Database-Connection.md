Update your local.xml file using this guide:

```
<connection>
   <host><![CDATA[my_container_name_1]]></host> -OR-  <host><![CDATA[mysql]]></host>
   <username><![CDATA[admin]]></username>
   <password><![CDATA[admin]]></password>
   <dbname><![CDATA[dev]]></dbname>
   <active>1</active>
</connection>
```
> **!MAGENTO NOTE!** It is HIGHLY recomended that if you are running Magento that you DO NOT mount your Magento root volume  due to Magento's large codebase. Instead run them inside of the web container. To remove the mounted /var/www/html volume go to the `docker-compose.yml` file and delete the line under volumes that looks like: `./var/www/html:/var/www/html`

> *See Github Issue: https://github.com/magento/magento2/issues/7859 - Hopefully this gets fixed soon!*
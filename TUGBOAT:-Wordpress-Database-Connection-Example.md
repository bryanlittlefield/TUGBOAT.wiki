Update your wp-config.php file using this guide:

```
// ** MySQL settings - You can get this info from the .env file ** //
/** The name of the database for WordPress */
define( 'DB_NAME', 'dev' );

/** MySQL database username */
define( 'DB_USER', 'admin' );

/** MySQL database password */
define( 'DB_PASSWORD', 'admin' );

/** MySQL hostname */
define( 'DB_HOST', 'my_container_name_db' ); -OR- define( 'DB_HOST', 'mysql' );
```

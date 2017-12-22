### TUGBOAT version 2.2.3 added the ability to mount files and scripts and then run a `build.sh` script post building the web service container.

Files and Directories placed in the TUGBOAT root under `./scripts/build-files` will be automatically added to `/usr/local/bin/build-files/` and then the build.sh script will run to execute. This allows for adding additional packages, replacing configurations, or adding any customizations you can think of control through the build.sh script.

Note that to enable this feature, the BUILD_FILES flag in the .env file must be set to true:
`BUILD_FILES=true`


----------------------------

Below is an example of for adding the **imagemagick** library.

In the `./scripts/build-files/build.sh file`

```
#!/bin/bash
sh /usr/local/bin/build-files/imagick.sh
```

In the `/usr/local/bin/build-files/imagick.sh` file
```
apt-get update \
    && apt-get install -y \
        libmagickwand-dev \
    && rm -rf /var/lib/apt/lists/* \
    && pecl install imagick-beta \
    && echo "extension=imagick.so" > /usr/local/etc/php/conf.d/ext-imagick.ini \
    && apt-get remove -y \
        libmagickwand-dev \
    && apt-get install -y \
        libmagickwand-6.q16-2 \
    && apt-get autoremove -y
```


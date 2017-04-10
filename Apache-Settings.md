# Apache settings (reference)

The settings below should help to deploy ditto without using docker.  Note that it has only been properly tested on Linux - the code provided for OS X is just a starting point.

### Linux
- Install apache2 (`sudo apt-get install apache2`)
- To configure apache2's root from `/var/www/`:
        - edit `/etc/apache2/sites-available/000-default.conf`, changing the `DocumentRoot /var/www` line to point at a custom folder - this will be the site root.
        - In the same file, create an Alias to the `/resources/album_content directory`:
                `Alias /album_content/ "/your/absolute/path/to/resources/album_content/"
                <Directory "/your/absolute/path/to/resources/album_content/">
                  Options FollowSymLinks
                  AllowOverride None
                  Require all granted
                </Directory>`

- edit `/etc/apache2/apache2.conf`, changing `<Directory /var/www/ >` to the site root
        - In the same file, and in the same `<Directory>` tag, change `AllowOverride None` to `AllowOverride All` (to enable the .htaccess file)
- Ensure that `mod_rewrite` is enabled (type `sudo a2enmod rewrite into terminal`)
- Ensure that album_content permissions are setup correctly:
                - `sudo chown $USERNAME:www-data /album_content`
                - `sudo chmod -R 775 /album_content`
- Restart the server: `sudo service restart apache2`

### Mac OSX
- `sudo vi /etc/apache2/httpd.conf`
- edit httpd.conf: `DocumentRoot /Library/WebServer/Documents` line to point at a custom folder
- In the same section change `AllowOverride None` to `AllowOverride All`
- Uncomment `LoadModule rewrite_module libexec/apache2/mod_rewrite.so`
- Setup album_content permissions (must be owned by _www user group, and must have write permissions)

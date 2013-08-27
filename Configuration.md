## Permissions
````
sudo setfacl -R -m u:www-data:rwx -m u:`whoami`:rwx app/{cache,logs}
sudo setfacl -dR -m u:www-data:rwx -m u:`whoami`:rwx app/{cache,logs}
````
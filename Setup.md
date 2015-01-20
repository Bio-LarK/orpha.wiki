### Log In
* Username and password (TODO: work out where these should be stored)

### Enable Modules
* Modules > Enable "Services", "Services Entity", "REST Server"

### Setup API
* Structure > Services > Add
* Machine-readable name of the endpoint: "api"
* Server: "REST"
* Path to endpoint: "api"
* Session authentication: yes

### Enable Clean URLS
* Configuration > Clean Urls > Run the clean URL test 
* If test succeeds move on to next section, otherwise
* FIXME: put sbin in PATH
* ```/usr/sbin/a2enmod rewrite``` = "Module rewrite already enabled"
* ```nano /etc/apache2/apache2.conf```
* Find ```AccessFileName .htaccess``` and add 
```
AllowOverride All
AccessFileName .htaccess
```
* I give up. Not working.

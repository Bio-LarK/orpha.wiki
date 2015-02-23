### DB Setup
* Make sure field_disorder_class_target_id in field_data_field_disorder_class and field_revision_field_disorder_class is NOT UNSIGNED INT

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
* ```sudo 2enmod rewrite``` = "Module rewrite already enabled"
* Check URL works: ```http://130.56.248.140/new_orpha/api/``` = "Services Endpoint "api" has been setup successfully."

### Setup API Options
* Structure > Services > api "Edit Resources"
* Server Tab >
* Response formatters "json" only
* Request parsing " application/json"
* Save

### Entity Processing
* Modules > Services Entity > Configure
* Enable "Clean Entity Processor"
* Save configuration 

### Resources
* Structure > Services > api "Edit Resources"
* Resources Tab >
* Enable "entity_node"


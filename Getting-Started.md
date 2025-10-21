This guide provides the necessary steps to install and enable the Custom Hybrid Authentication Module. This module allows for a dual authentication system, checking credentials against both the local FreeScout database and the organisational LDAP directory.

## Installation
* Deploy the Module: Place the CustomAuth module folder into the Modules/ directory of your FreeScout installation. The module's directory structure includes the core authentication logic (HybridUserProvider.php) and the LDAP connection service (LdapAuthenticator.php).

* Verify Module Files: Ensure the module.json files are present within the CustomAuth directory (for freescout to recognise a custom module).

## Start Containers
To start the docker container run: 
```Bash
cd ticket
docker compose up -d
```
Once every containers are created and started. One can monitor the starting process through log: 
```Bash
# For example we want to see the logs of ticket-app container
docker compose logs ticket-app
```

If everything is fine, the service is correctly set up and should be available online. 

## Activate Module
Once these steps are completed, the custom module needs to be manually activated to enable LDAP. There are two routes to take.

### 1. CLI
```Bash
# Go into the container
docker compose exec ticket-app sh

# Go to the root directory
cd www/html

# Activate Module through command line
php artisan module:enable CustomAuth

# Additionally, you can see the list of modules available to you
php artisan module:list
```

### 2. UI
Or we can use the UI to enable custom module. First, log in using the admin account. Go to "Manage » Modules » Installed Modules", click the activate button to enable Module. 
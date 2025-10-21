## CustomAuth
This module registers a custom authentication method to allow LDAP authentication against college database, letting people with Imperial account log in with ease. 

Essentially, the authentication first attempt to log users via the local database, and will fall back to LDAP if local database authentication fails. If a user logged in via LDAP, a user account will be created with the user email and a random password as a record of this user.
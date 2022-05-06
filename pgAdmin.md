
## pgAdmin

Its a Postgres Administration tool

## Requirements
- Postgres


## Installation Instructions

If you didn't select to install it in the initial setup you can install it by running this command

```sh
/opt/lemp/installers/pgadmin.sh
```

## Default Credentials

The default login will be admin@$HOSTNAME and the password would be pgadmin. The pgadmin interface is itself protected by basic authentication scheme used by nginx. I recommend using a secure password at nginx level and also to change passwords when you are able to login.


## WebUI

pgAdmin dashboard is publicly accessible using nginx on port 6210 with server name mapped to your hostname. 


## Work in Progress
- Testing
- Changing default username and password
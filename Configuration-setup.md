#Configuration setup
This page describes how the configuration settings are defined in dFlow

##Structure
The Configuration is divided into the following files:
* /config/config.yml - Generic configuration data which is not environment dependent or secret. 
* /config/config_secret.yml - Secret data, API-keys, authentication URL
* /config/database.yml - Database connection information per environment
* /config/passwd - Default user information, any users added here will be created upon application start.
* /config/workflows.yml - Workflow information, defining flows, flow steps and possible processes.
* /config/deploy/production.rb - Deployment configuration, necessary to be able to deploy using Capistrano.
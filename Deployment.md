# Deploying OpenTera on a server

Those setup instructions suppose a pre-installed and configured Ubuntu 20.04 server installation, either in a virtual machine or on a physical machine.

## Pre-requisites

This section configures the depending packages and software before installing the main OpenTera server.

***

### Postgresql

***

1. Install Postgresql package: `sudo apt-get install postgresql`

2. Change default `postgres` user password for a more secure installation: 

    > sudo -u postgres psql

    > ALTER USER postgres PASSWORD 'TypeThePasswordHere';

3. (Optional) Setup a local pgAdmin instance to connect to postgresql database (optionally using a SSH tunnel)

4. Create `teraagent` user in database (or name of your choice, but will have to be adjusted in the config section below):
    > CREATE USER teraagent WITH ENCRYPTED PASSWORD 'TypeUserPasswordHere';

5. Create required database and assign `teraagent` user to them:
    > CREATE DATABASE opentera WITH OWNER=teraagent;

    > CREATE DATABASE openterafiles WITH OWNER=teraagent;

    > CREATE DATABASE openteralogs WITH OWNER=teraagent;



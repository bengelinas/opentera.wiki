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

6. Don't forget to quit the postgres console: `\q`

***

### Redis

***

1. Install redis server: `sudo apt-get install redis-server`

2. (Optional, but strongly recommended) Setup a password to the redis server instance: 
    > `sudo nano /etc/redis/redis.conf`

    > Edit the line `requirepass` and set your password
 
    > Save, close and restart the redis server: `sudo systemctl restart redis.service`


***

### nginx

***
Only basic configuration is done here - specific OpenTera configuration is done below

1. Install nginx: `sudo apt-get install nginx`

***

### Python environment (using miniconda)

***
1. Follow the instructions [here­](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html) to download and install miniconda

2. When requested, execute the `conda init` command

3. Close your shell and restart it again




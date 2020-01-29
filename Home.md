# Starting the project
_**Docker desktop must be running**_

1. Clone the docker project from github (make any change to .env passwords/users, etc)
2. Open git bash and cd into project. I cloned the fontanalib-drupal project into my projects folder so:
	* `cd projects/fontanalib-drupal`
3. Build the container images (staging container is commented out, but should be uncommented when ready for staging):
	* `docker-compose build php`
	* `docker-compose build staging`
4. Start the containers to launch the project (dev)
	* `docker-compose up`
	* OR in non-interactive `docker-compose up -d`

When you start the containers, the drupal development volume will be populated by the “php” container on build. 

# Drupal Installation (DEV):
[http://dev.fontanalib.localhost:8000](http://dev.fontanalib.localhost:8000)
1. Standard Installation
2. Setup Database:
* Database Type:  MySQL, MariaDB, Percona Server, or equivalent
* Database Name: `fontanalib_d8` (set in .env)
* Database username: `drupal` (set in .env)
* Database password: `drupal` (set in .env)
* Advanced Options:
     * Host: `db`

This is an extended version of the dockerisation process - specifically for Django projects. Some steps are the same as in simple python projects. However, additional steps are necessary.

1. Create a file called config in the home directory of your project. 

***
2. It is recommended to create two different settings files (development and production) in case different settings are needed for each environment. In the projects main folder create a folder called "settings" and in it two files called "development.py" and "production.py". For now copy and paste the existing settings file content in both files.

3. In the config folder create a file called .env . This file contains the **environment variables of THE CONTAINER**. These are used in the docker-compose file. It should include something like this:

``` 
SETTINGS=i2amparis.settings.development

PORT=8000

PARIS_HOSTNAME=i2amparis_platform

POSTGRESS_USER=postgres
POSTGRESS_PASSWORD=sssshmmy
POSTGRESS_HOST=i2amparis_db
POSTGRESS_PORT=5432
POSTGRESS_DB=i2amparis_db

```
_Note: See that the settings environment variable defines which settings are going to be used for the creation of the container_

***
	
4. In the config directory create a file called Dockerfile. This will include all the commands to initialize the project in a docker container:

```FROM python:3.7-slim

RUN apt-get update && apt-get install -y netcat && apt-get install dos2unix

# User arguments on Dockerfile build
ARG SETTINGS
ARG PORT

# Set working directory
WORKDIR /opt/i2amparis

# Install Project requirements
COPY requirements.txt .
RUN pip3 install -r requirements.txt

COPY . .

# Copy .env file to settings
COPY config/.env i2amparis/settings
COPY config/.env i2amparis/

EXPOSE ${PORT}
RUN dos2unix config/run.sh
CMD bash config/run.sh
```
		
_Explanation:_
* `FROM python:3.7-slim ` 
Selects python version 
* `RUN apt-get update && apt-get install -y netcat` 
Installs nc -z. This command allows to check if a port is active.
_**TIP:** It is usually useful in cases that the initialization of some components require that other components are up and running._
* `WORKDIR /opt/i2amparis`
Defines the working directory of the docker container
* `COPY requirements.txt .`
Copies the requirement file to the working directory of the container
* `RUN pip3 install -r requirements.txt`
Installs the requirements.
* `COPY . .`
Copies all files from the local directory to the working directory of the container.
* `CMD bash config/run.sh`
Runs the given bash script. _This is usually the final command in a Dockerfile._

***

5. In the **production settings** file add whitenoise in the MIDDLEWARE as displayed below. (you can also see [http://whitenoise.evans.io/en/stable/django.html](http://whitenoise.evans.io/en/stable/django.html) )

``` 
MIDDLEWARE = [
  'django.middleware.security.SecurityMiddleware',
  'whitenoise.middleware.WhiteNoiseMiddleware',
  # ...
] 
```
***

6.In the **production settings** file import environ:
``` 
import environ

env = environ.Env()
environ.Env.read_env()
```

***

7. In the project main folder look for the wsgi.py file and set up the settings as shown below (different case for each environment):
```
import os, sys
import environ

env = environ.Env()
if "SETTINGS" not in env:
    settings_file = "i2amparis.settings.development"
else:
    environ.Env.read_env()
    settings_file = env("SETTINGS")

os.environ.setdefault('DJANGO_SETTINGS_MODULE', settings_file)
sys.path.append('/opt/i2amparis')

from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'i2amparis.settings')

application = get_wsgi_application()
```
	
8. Create the run.sh file inside the config directory and include the following bash commands:
		
``` 
#!/usr/bin/env bash

python manage.py collectstatic --noinput --settings=${SETTINGS}

echo "Run Gunicorn"
gunicorn --workers=4 -b 0.0.0.0:${PORT} i2amparis.wsgi:application

  ```
	
_**Explanation:** the command nc -z checks the port and returns whether it is active or not. This is necessary for guaranteeing Postgres is up and running  before the rest of the code is executed._

_**IMPORTANT TIP:** If on windows, there is a problem with the EOL characters. Once you have completed the script DO NOT FORGET to open the run.sh file using Notepad++ and replace all \r\n with \n. Then save the file. **DO NOT COPY AND PASTE THE CONTENT AFTER YOU HAVE FIXED IT. IT WILL NOT WORK.**_

_**Update:** This problem on windows is now handled using the commands "apt-get install dos2unix" and "RUN dos2unix config/run.sh"._
	
***

9. Next we need to create a docker-compose file in the config directory called docker-compose.yml. This should contain the following:


```
version: '3'

networks:
  config_i2amparis:
    external: true

services:
   i2amparis_db:
    build: .
    hostname: ${POSTGRESS_HOST}
    container_name: ${POSTGRESS_HOST}
    restart: always
    command: ["-c", "shared_buffers=3GB", "-c", "max_connections=1000", "-c", "idle_in_transaction_session_timeout=1min"]
    ports:
      - 5435:5432
    volumes:
      - i2amparis_db_volume:/var/lib/postgresql/data
      - ../db_new.sqlite3:/var/lib/sqlite3/db_new.sqlite3
      - ./migration_from_sqlite3_to_postgres_command:/migration_from_sqlite3_to_postgres_command
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin
      POSTGRES_DB: admin
    networks:
      - config_i2amparis


  i2amparis:
    container_name: ${PARIS_HOSTNAME}
    hostname: ${PARIS_HOSTNAME}
    restart: always
    networks:
      - config_i2amparis
    build:
      context: ".."
      dockerfile: config/Dockerfile
      args:
        SETTINGS: ${SETTINGS}
        PORT: ${PORT}
    ports:
      - ${PORT}:${PORT}
    environment:
      SETTINGS: ${SETTINGS}
      PORT: ${PORT}
      POSTGRESS_USER: ${POSTGRESS_USER}
      POSTGRESS_PASSWORD: ${POSTGRESS_PASSWORD}
      POSTGRESS_HOST: ${POSTGRESS_HOST}
      POSTGRESS_PORT: ${POSTGRESS_PORT}
      POSTGRESS_DB: ${POSTGRESS_DB}
    depends_on:
      - qualichain_db


```

_Notes: _
_* The "external: true" option allows the network to be used by other projects (containers created in other repositories) in order to belong to the same network and communicate. When this is true no new networks are created , the existing "shared" one is used._

_* The volumes create a connection between the outside directory and inside directory of the container. When changes occur to one they are applied to the other as well._

_*  Docker-compose has "args" and "environment". The args are used by the Dockerfile. The environment variables are valid and used once the container is created._

***

10. Commit all changes and push them to the remote directory.
	
***
	
11. In the config file run the following command to build the images and create every container: 
`docker-compose up -d --build`

### **IMPORTANT!!!**
* Gunicorn has its own user (not the root user) so in the settings file the 'environ' software to load the environment variables.

* In some cases, the production server in linux retrieves the static files from ../static so you may need to change that in the settings file if collectstatic does not work. 

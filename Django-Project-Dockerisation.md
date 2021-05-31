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
sys.path.append('/opt/visualisation_engine')

from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'i2amparis.settings')

application = get_wsgi_application()
```
	
8. Create the run.sh file inside the config directory and include the following bash commands:
		
``` 
#!/usr/bin/env bash

python manage.py collectstatic --noinput --settings=${SETTINGS}
echo 'Waiting for Postgres...'
while ! nc -z ${POSTGRES_HOST} 5432; do
    sleep 0.1
done
echo "Run Gunicorn"
gunicorn --workers=4 -b 0.0.0.0:${PORT} i2amparis.wsgi:application

  ```
	
_**Explanation:** the command nc -z checks the port and returns whether it is active or not. This is necessary for guaranteeing Postgres is up and running  before the rest of the code is executed._

_**IMPORTANT TIP:** If on windows, there is a problem with the EOL characters. Once you have completed the script DO NOT FORGET to open the run.sh file using Notepad++ and replace all \r\n with \n. Then save the file. **DO NOT COPY AND PASTE THE CONTENT AFTER YOU HAVE FIXED IT. IT WILL NOT WORK.**_

_**Update:** This problem on windows is now handled using the commands "apt-get install dos2unix" and "RUN dos2unix config/run.sh"._
	
***

5. Next we need to create a docker-compose file in the config directory called docker-compose.yml. This should contain the following:

```version: '3.7'

networks:
  test_module:
    driver: bridge

volumes:
  postgres_db:

services:
  postgres_db:
    image: postgres:11
    hostname: ${POSTGRES_HOST}
    container_name: postgres_db
    restart: always
    ports:
      - 5432:5432
    volumes:
      - postgres_db:/var/lib/postgresql/data
      - ../postgres_schema/my_schema.sql:/docker-entrypoint-initdb.d/my_schema.sql
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    networks:
      - test_module

  test_function:
    hostname: test_function
    container_name: test_function
    restart: always
    build:
      context: ".."
      dockerfile: config/Dockerfile
    environment:
      POSTGRES_HOST: ${POSTGRES_HOST}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}

    depends_on:
      - postgres_db
    networks:
      - test_module
```

6. Commit all changes and push them to the remote directory.
	
***
	
7. In the config file run the following command to build the images and create every container: 
`docker-compose up -d --build`

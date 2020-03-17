To dockerize the created project follow these steps:

1. Create a file called config in the home directory of your project.

***

2. In the config folder create a file called .env . This file contains the **environment variables of THE CONTAINER**. These are used in the docker-compose file. It should include something like this:

``` 
POSTGRES_USER=postgres
POSTGRES_PASSWORD=admin
POSTGRES_DB=jobs
POSTGRES_HOST=postgres_db
```


***
	
3. In the config directory create a file called Dockerfile. This will include all the commands to initialize the project in a docker container:

```FROM python:3.7-slim
RUN apt-get update && apt-get install -y netcat
WORKDIR /opt/test_component
COPY requirements.txt .
RUN pip3 install -r requirements.txt
COPY . .
CMD bash config/run.sh
```
		
_Explanation:_
* `FROM python:3.7-slim ` 
Selects python version 
* `RUN apt-get update && apt-get install -y netcat` 
Installs nc -z. This command allows to check if a port is active.
_**TIP:** It is usually useful in cases that the initialization of some components require that other components are up and running._
* `WORKDIR /opt/test_component`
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
	
4. Create the run.sh file inside the config directory and include the following bash commands:
		
``` #!/usr/bin/env bash

echo 'Waiting for Postgres...'
while ! nc -z ${POSTGRES_HOST} 5432; do
    sleep 0.1
done
echo 'Postgres Initialization completed'
python test_function.py
while true; do
    sleep 0.1
done
  ```
	
_**Explanation:** the command nc -z checks the port and returns whether it is active or not. This is necessary for guaranteeing  Postgres is up and running  before the rest of the code is executed._

_**IMPORTANT TIP:** If on windows, there is problem with the EOL characters. Once you have completed the script DO NOT FORGET to open the run.sh file using Notepad++ and replace all \r\n with \n. Then save the file. **DO NOT COPY AND PASTE THE CONTENT AFTER YOU HAVE FIXED IT. IT WILL NOT WORK.**_
	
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

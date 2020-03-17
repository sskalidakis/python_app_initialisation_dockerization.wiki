Welcome to the python_app_initialisation_dockerization wiki! This is a detailed guide to initialize a python application project (including a PostgreSQL database) along with its dockerization process, _FOR DUMMIES_. Let's start!


1. Create a new or clone an existing project in the directory of your preference (this will be your home directory). Let's suppose the project requires a POSTGRESQL database to work as expected and you have the schema ready in your home directory inside a folder called "postgres_schema", in SQL format.
***

2. If the project is new, add it to git :
  * Go to the home directory of your project.
  * Run the following commands:

  `git init`

  `git add .`

  `git commit -am "project initialisation message"`

***

3. Create a virtual environment outside the folder of the project. _This aims at avoiding including all the downloaded libraries in the docker image when dockerizing the application_. The virtual environment can be created when initializing a new project or after it has been cloned using the command:

  `python -m venv /path/to/new/virtual/environment`
	
  _**IMPORTANT TIP**:Install venv, if not already installed to complete that step._

  `python -m pip install --user virtualenv`

***

4. Once the virtual environment is installed and active (_you can see that from your terminal_):
  * If the project is cloned, install all libraries existing in the requirements.txt file using the command:
  `pip install -r /path/to/requirements.txt`  (_please select the proper path_)
  * If the project is new, create the requirements.txt file in your home directory and install any library you wish. In this example we need to install PostreSQL. So, run the command:

  `pip install postgres`

  To include the new libraries in the requirements.txt you can use the command:

  `pip freeze > requirements.txt`

***

5. Create a python file where your code will be placed. In this example it is called test_function.py 

***

6. Create a settings.py file to your home directory to define the **environment variables of your project**. Include code like:

```
import os

APPLICATION_PARAMETER = os.environ.get('APPLICATION_PARAMETER', 'my_parameter')

POSTGRES_HOST = os.environ.get('POSTGRES_HOST', 'localhost')
POSTGRES_USER = os.environ.get("POSTGRES_USER", "postgres")
POSTGRES_PASSWORD = os.environ.get("POSTGRES_PASSWORD", "admin")
POSTGRES_DB = os.environ.get("POSTGRES_DB", "postgrs_name")
```

***

7. It is also recommended to create a CHANGELOG.md file to document changes in the code by date. (not necessary)

***

8. Initialize Github repository.
_**IMPORTANT TIP**: Avoid choosing License and ReadMe file creation at the moment to avoid errors when pushing your project to the remote repo. You can do this later._

***

9. Once you commit all the changes above, push the first version of the application to the created repository using the following steps.
* Copy repository's URL
* Execute commands: 

`git remote add origin remote_repository_URL`
	
`git remote -v`
		
`git push origin master`

***

10. On Github create new file, called LICENSE (choose one of the available templates eg. MIT) and create README.md . Pull the changes to your local branch by executing the commands:

`git branch --set-upstream-to=origin/master master`

`git pull`

_**TIP**: The first command sets the connection between your local and remote repository._

***

11. Create a git ignore file called .gitignore. Copy and paste in it the content of this file:
[.gitignore content](https://github.com/sskalidakis/python_app_initialisation_dockerization/blob/master/.gitignore)

***

12. Commit and push all the changes and the project is set up. You can continue to the [Python Project Dockerization](https://github.com/sskalidakis/python_app_initialisation_dockerization/wiki/Python-Project-Dockerization)




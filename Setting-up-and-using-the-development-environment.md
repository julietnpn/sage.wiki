# Mac: 

Install [homebrew](https://docs.brew.sh/Installation) to install/upgrade git, python 3, and postgres 

Always update homebrew before installing anything:
`$ brew update`
`$ brew doctor`

Note: you may be prompted to install Xcode and agree to the license terms.

Install postgres
`$ brew install postgres`
Optional: Postgres.app may be helpful for stopping and starting the server (though this can be done in the terminal as well)

[Install pgAdmin](https://www.pgadmin.org/)

Install python
`$ brew install python3`


Install django
`$ pip3 install django`


Update: Instead of below, install the packages from the requirements.txt:

`$ pip3 install -r requirements.txt`


Install django packages that we are using

`$ pip3 install djangorestframework`

`$ pip3 install django-comments-xtd`

`$ pip3 install django-compressor`

(you may also need whitenoise, psycopg2, and dj-database-url if this command doesn’t install them for you)




Install git
`$ brew install git`

Clone the repository into the directory of choice:
`$ git clone https://github.com/julietnpn/sage.git`
`$ git pull`


Build the database using pgAdmin:
(if not prompted to create a user/role and password when opening pgAdmin, try using the account name for the account you are logged in as on Mac)

Create a db in pgadmin named django-plants and restore it with the most recent backup - a .backup file in SAGE/db.backups

Create a db in pgadmin named django-plants(or whatever you like, just make sure you change the NAME in settings) and restore it with SAGE/plantsproject/settings.py:
	you can find lots of configurations here to change.
	find DATABASES = { 
	and change the settings appropriate to your database. 
	Since it is postgres you may only need to change NAME, USER, and PASSWORD


Run the server:
Confirm that postgres is running (e.g., start the postgres app, or using the terminal $ postgres -D /usr/local/var/postgres) 
Go to directory SAGE/
`$ python3 manage.py runserver`

Access the database public interface
localhost:8000


Create an account and log in. If you restore your database in the future, you will need to re-create your log in. Ask Juliet for instructions on how to make your log in persistent if you're a long term developer on this project.



## Updating development environment on Mac:

Always update homebrew before installing anything:
`$ brew update`
`$ brew doctor`

To upgrade everything that is out of date in your brew library including python, postgres, and git:
`$ brew upgrade`

To only upgrade python:
`$ brew upgrade python`

To only upgrade postgres:
`$ brew upgrade postgresql`

To only upgrade git:
`$ brew upgrade git`


Upgrade django:
`$ pip3 install --upgrade django`


# Commands for development:
* Running the project:
`python3 manage.py runserver`
* Processing transactions:
`python3 manage.py process_transactions`
* Restoring CSV files:
`python manage.py restorecsv`
* Ignore pyc files:
.gitignore contains `*.pyc` so that no pyc files are automatically added. If they are added, they were intentionally done so by someone, probably because they didn’t know what they were doing.
* Add settings.py to the skip list: 
`git update-index --skip-worktree settings.py`
That will ignore changes to that file, both local and upstream, until you decide to allow them again with:
`git update-index --no-skip-worktree settings.py`
You can get a list of files that are marked skipped with:
`git ls-files -v . | grep ^S`

# Windows:

Dowload and install git: https://git-scm.com/download/win

Instal postgres: http://www.postgresqltutorial.com/install-postgresql/



Download Django from djangoproject.com
install it: python setup.py install
	Hint: on Windows, add the following to PATH:C:\Python33\;C:\Python33\Scripts; (change depending on python version)
	verify:
		>>> import django
		>>> django.VERSION
		(1, 8, 5, 'final', 0)

from cmd or terminal go to python33\Scripts and start a new project named plantsproject
	$ cd \Python33\Scripts
	$ python django-admin startproject plantsproject
	after running this you are going to have a folder named plantsproject

copy all the folders I uploaded to your plantsproject folder created in Scripts.

create a db in pgadmin named django-plants(or whatever you like, just make sure you change the NAME in settings) and restore it with djangodb0.backup
go to \Python33\Scripts\plantsproject\plantsproject\settings.py:
	you can find lots of configurations here to change.
	find DATABASES = { 
	and change the settings appropriate to your database. 
	Since it is postgress you may only need to change NAME, USER, and PASSWORD
	
from cmd go to \Python33\Scripts\plantsproject
	run this:
		python manage.py runserver

if the database is the same it will work now and you can access web interface on localhost:8000/admin
username: moin
password: 654321

if its not you might need to run syncdb befor runserver (which might alter database):
	python manage.py syncdb
	
if you like to have your own account with all accessibilities you can create superusers:
	python manage.py createsuperuser
	Username: <your username>
	Email address: <your address>
	Password:
	Password (again):


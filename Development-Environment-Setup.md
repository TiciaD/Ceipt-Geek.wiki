# Overview

## Setup
1. To setup a development environment, first clone the repo using: 

   - `git clone git@github.com:TiciaD/Receipt-Tracker.git` or `git clone https://github.com/TiciaD/Receipt-Tracker.git` 

2. Add the secret key by:
   - `cd server/core`
   - Rename `sample.env` to `.env`
   - Replace `<secret_key>` with the actual SECRET KEY

3. In the server folder, setup a virtual environment and activate it: 

   - `cd server`  
   - `pip install virtualenv`  
  
   For Windows using PowerShell:  
   - `python -m venv <virtual-environment-name>`  
   - `<virtual-environment-name>\Scripts\Activate.ps1`

   For Mac/Linux using bash/zsh:  
   - `python3 -m venv <virtual-environment-name>`  
   - `source <virtual-environment-name>/bin/activate`

4. Next install requirements and create a superuser: 

   - `pip install -r requirements.txt`  
   - `python manage.py createsuperuser`  

5. Migrate data using:  

   - `python manage.py migrate`
   - `python manage.py migrate --run-syncdb`

6. Finally run the server using:  

   - `python manage.py runserver`

7. If you'd like to seed your database use:
   - `python manage.py seed`

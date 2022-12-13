# Overview

## Setup
1. To setup a development environment, first clone the repo using: 

   - `git clone git@github.com:TiciaD/Receipt-Tracker.git` or `git clone https://github.com/TiciaD/Receipt-Tracker.git` 

2. In the server folder, setup a virtual environment and activate it: 

   - `cd server`  
   - `pip install virtualenv`  
  
   For Windows using PowerShell:  
   - `python -m venv <virtual-environment-name>`  
   - `<virtual-environment-name>\Scripts\Activate.ps1`

   For Mac/Linux using bash/zsh:  
   - `python3 -m venv <virtual-environment-name>`  
   - `source <virtual-environment-name>/bin/activate`

3. Next install requirements and create a superuser: 

   - `pip install -r requirements.txt`  
   - `python manage.py createsuperuser`  

3. Migrate data using:  

   - `python manage.py migrate`  

4. Finally run the server using:  

   - `python manage.py runserver`

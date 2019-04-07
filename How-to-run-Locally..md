This project was first started using this tutorial:
https://wsvincent.com/django-contact-form/

I roughly structured the project the same as that tutorial with a few modifications, namely having multiple pages and persisting data with models. Hence, that document will be followed pretty closely here. After cloning the repository:

1. Make sure you have python3 installed on the local machine. 
2. Open up a command line tool for your operating system: bash in Mac/Linux or Powershell in Windows.
3. Run 'pip install virtualenv'
4. Go into the directory of the cloned repository.
5. In this directory, there should be two subdirectories: strike_pledge and venv.
   Activate the virtual environment in venv. If you aren't familiar with python, a virtual environment essentially is a container of all of the project's dependencies. This is done differently on Windows Systems and Unix-based systems like Linux and Mac.  
   a. For Windows 10: In PowerShell, run './venv/Scripts/activate'  
   b. For Mac: In bash, run 'Source ./venv/bin/activate'
6. Once the virtual environment is activated, go into the strike_pledge directory.
7. Now the built-in database has to be created. This database will be changed out in production. It's currently there to get this prototype running and to demonstrate data-persistence. This is done with 'manage.py' in the current directory. You have to use the python command to get it running. Run these two commands:  
   a. For Windows 10:  
      'py manage.py makemigrations'  
      'py manage.py migrate'  
   b. For Mac:  
      'python3 manage.py makemigrations'  
      'python3 manage.py migrate'    
8. Now that the database is present, the next step is starting the server. This is done with 'manage.py' as well.  
   a. For Windows 10: 'py manage.py runserver'  
   b. For Mac: 'python3 manage.py runserver'  
9. It should show in the command line that the server is currently running on localhost:8000. The first page of the application is located at http://localhost:8000/email/. Copy and paste this URL into a web broswer while the command line shows that the server is still running.
10. Once a proper kaiser-permanente email address is submitted, a mock email message will be sent to the console with a link that we need to copy and paste into the browser. The link is of this format:
http://localhost:8000/validate/?&e=[hashed_value]
11. On this page, input optional contact information then click "Count your Pledge!" to persist the pledge into the database.
12. You should now be redirected back to the beginning page.
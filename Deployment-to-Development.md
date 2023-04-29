# Instructions

0. Go to the `manage.py` file and Change line 9 to .prod from .dev. What this lets you do is run commands locally that'll let the changes hit heroku and aws
1. Run `python manage.py makemigrations` then do `python manage.py migrate`
2. Create a superuser through the shell, be sure to use your real email and create a strong password. You are creating your user for the site. `python manage.py createsuperuser`

3. The setup script we are about to run will need that to fetch and attach permissions to you
4. In your shell, make sure you are in the halo parent directory. 
5. cd setup/
6. `sh run_clickstart.sh`
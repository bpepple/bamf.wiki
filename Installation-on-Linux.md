This has been tested on Fedora 27, but for other distribution it's not really much different other than using your distributions package management system, instead of `dnf` when installing redis. **Note**: While this is still in the early stages of development, these instructions will be for using it with Django's built-in server instead of a proper production installation.

** Note **: I switch the db from SQLite to Postgresql and still need to update the instructions for this change.

#### Create the Virtual Environment and Install Redis ####

1. Run the following commands in Terminal:
    1. Install redis: `sudo dnf install redis`
    2. Install Virtual Environment: `pip install virtualenv`
    3. Change to the directory you want install Bamf. For example, if you want to install this in your Documents folder: `cd ~/Documents/`
    4. Create your virtual environment: `virtualenv -p python3 virt`
    5. Activate virtual environment: `source virt/bin/activate`

#### Install Bamf ####

1. Download the repository, unarchive it, and rename it to `bamf`.
2. Copy `bamf` to the `virt` directory.
3. Run the following commands in Terminal:
    1. Change into the bamf directory: `cd ~/Documents/virt/bamf`
    2. Install dependencies: `pip install -r requirements.txt`
    3. Install django-solo from git: `pip install -e git+https://github.com/lazybird/django-solo.git@4ba01cd66f1c4b1886cec0bdf81887954254ef15#egg=django-solo`
    4. Generate a secret key (for Django security): `python manage.py generatesecretkey`
    5. Create your database: `python manage.py migrate`
    6. Create your admin user: `python manage.py createsuperuser`
    7. Open a second terminal window and run the following commands:
    8. Change into the `virt` directory: `cd ~/Documents/virt`
    9. Activate virtual environment: `source virt/bin/activate`
    10. Change into the `bamf` directory: `cd ~/Documents/virt/bamf`
    11. Start the redis server: `sudo systemctl start redis`
    12. Start up huey for task management: `python manage run_huey`
    13. Keep redis & huey running!
    
#### Get Running! ####

1. Start your local server: `python manage.py runserver`
    * For example: `python manage.py runserver`
1. In your browser, go to `http://[YOUR IP ADDRESS]:8000`
    * For example: `http://192.168.1.30:8000` 
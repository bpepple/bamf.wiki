This has been tested on Fedora 27, but for other distribution it's not really must different other than using your distributions package management system, instead of `dnf` when installing redis.

#### Create the Virtual Environment and Installing Redis ####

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
    1. Change into the tenmaserver directory: `cd ~/Documents/virt/bamf`
    2. Install dependencies: `pip install -r requirements.txt`
    3. Generate a secret key (for Django security): `python manage.py generatesecretkey`
    4. Create your database: `python manage.py migrate`
    5. Create your admin user: `python manage.py createsuperuser`
    4. Open a second terminal window and run the following commands:
    1. Change into the `virt` directory: `cd ~/Documents/virt`
    2. Activate virtual environment: `source virt/bin/activate`
    3. Change into the `bamf` directory: `cd ~/Documents/virt/bamf`
    4. Start the redis server: `sudo systemctl start redis`
    4. Start up huey for task management: `python manage run_huey`
    5. Keep redis & huey running!
    
#### Get Running! ####

1. Start your local server: `python manage.py runserver [YOUR IP ADDRESS]:8000`
    * For example: `python manage.py runserver 192.168.1.30:8000`
1. In your browser, go to `http://[YOUR IP ADDRESS]:8000`
    * For example: `http://192.168.1.30:8000` 
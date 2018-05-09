# Python
* Python: `$ sudo apt-get install python`<br>
* Python3:`$ sudo apt-get install python3`<br>
* For Python 2.x pip:`$ sudo apt-get install python-pip`<br>
* For Python 3.x pip:`$ sudo apt-get install python3-pip`<br>
* pip upgrade:`pip install --upgrade pip`<br>

The problem about import _tkinter # If this fails your Python may not be configured for Tk:<br>
`import matplotlib`<br>
`matplotlib.use('agg')`<br>
`import matplotlib.pyplot as plt`<br>

# Virtualenc
Install:<br>
`$ sudo apt-get install python-virtualenv`<br>
`$ sudo pip install virtualenv # sudo may by optional`<br><br>
Create the virtualenv:<br>
`$ virtualenv -p $( which python3.4 ) .lpvenv`<br>
<br>
IF there is the following problem in python3.6:<br> 
_zipimport.ZipImportError: can't decompress data; zlib not available in ubuntu_ <br> 
Plrase, install this first: `sudo apt-get install zlib1g-dev`<br>
<br>
_pip is configured with locations that require TLS/SSL, however the ssl module in Python is not available. <br>
Plrase, install this: `sudo apt-get install python3-dev libffi-dev libssl-dev`<br>
<br>
Then, install python3.6 with root privilege, again<br>
`sudo ./configure`<br>
`sudo ./configure --enable-optimizations`<br>
`sudo make -j8`<br>
`make test`<br>
`make altinstall`<br>
<br>
Active the virtualenv:<br>
`$ source .{virtualName}\bin\active`<br><br>
Deavtice the virtual"<br>
`$ deactive`

# Django
Create a django project<br>
`django-admin startproject {projectName}`<br>

If there is the following problem:
django.core.exceptions.ImproperlyConfigured: Error loading either pysqlite2 or sqlite3 modules (tried in that order): No module named '_sqlite3'<br>
Please install:<br>
`sudo apt-get install python-sqlite`<br>

# PostgreSQL
**Install PostgreSQL**<br>
`sudo apt-get install postgresql`<br><br>
**Set root user credentials**<br>
Login to PostgreSQL shell using the command<br>
`sudo -u postgres psql`<br><br>
Then set root user credentials using the command<br>
`ALTER USER postgres PASSWORD 'newpassword';`<br><br>
You can now exit the PostgreSQL shell using the command<br> `\q`.<br><br>
You can login to the PostgreSQL shell using the command<br><br>
`psql -U postgres -h localhost`<br><br>
**Install pgAdmin**<br>
`sudo apt-get install pgadmin3`<br><br>

Reference: https://askubuntu.com/questions/831262/how-to-install-pgadmin-4-in-desktop-mode-on-ubuntu?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa





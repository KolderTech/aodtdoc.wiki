## BSU Servers Explained

The metaData for the Atlas of drowned towns is hosted in an AWS RDS database.
The web pages are served up from Vercel, Heroku, and Amazon S3.

However the actual Files that make up the Atlas of Drowned Towns collection are hosted on a Boise State University Virtual Machine managed by Boise State OIT.  The details for this systems configuration are as followed.

* On campus the virtual machine is named: mec402-lxd-02.boisestate.edu
* The domain name mec402.boisestate.edu is configured to point to mec402-lxd-02.boisestate.edu by OIT.
* for mec402.boisestate.edu to be accessed from off campus the Firewall on the machine must be configured properly.
* Apache needs to be installed and running on the machine.
* Python needs to be installed and running on the machine. 
* proper python packages need to be installed
* * mysql module needs to be installed
* A proper web certificate needs to be configured for mec402.boisestate.edu so that URIs can be accessed with **https:**.  This is important or conflicts in security issues will break many things.
* OIT has to set up the web certificate.


In order for the Atlas of Drowned Towns to function properly a developer needs to ensure all of the above is setup and functioning.


## Old Notes

In July of 2024 the old file server mec402-lxd-01.boisestate.edu was converted to mec402-lxd-01.boisestate.edu
sudo dnf install mysql

sudo yum install python3-devel mysql-devel pkgconfig
pip install mysqlclient 
pip install mysql-connector
sudo /usr/local/bin/pip install mysql-connector
sudo /usr/local/bin/pip install sqlalchemy
sudo /usr/local/bin/pip install marshmallow_sqlalchemy

In Python code need:
print("Access-Control-Allow-Origin: *")
print("Content-Type: text/json\n")

sudo /usr/local/bin/pip3 install marshmallow-sqlalchemy==0.24.0 mysql-connector-python==8.0.19 mysql-connector-repackaged==0.3.1 SQLAlchemy==1.3.9 Flask-SQLAlchemy==2.4.4







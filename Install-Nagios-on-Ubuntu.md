**# Install Nagios on Ubuntu**



![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/2ed7b6db-f45d-4141-8184-d2eb84e20dd7)


**Introduction**
Nagios is an open-source tool for monitoring network applications, services, and other essential network devices. It detects faults through active monitoring and sends notification alerts when suspicious activity is detected. Similarly, it sends notifications when devices or services are back to their functional state.

It works on a Server/Agent architecture where the server that hosts Nagios (core) uses plugins to communicate with remote hosts through agents like the Nagios Remote Plugin Executor. The final reports generated from the logs are visually represented through the user interface.

👍 **Q: How to install Nagios on Ubuntu ?**

**Prerequisites**
### Create a **[root]** user with sudo access by using below command.

 1. Sudo -i

 2. Enter you password:    

 3. you will be root user 

*****1. **Install and Configure Nagios Core*****

## Update the system packages

apt update       or      apt-get update

## Install all the required packages

apt install wget unzip curl openssl build-essential libgd-dev libssl-dev libapache2-mod-php php-gd php apache2 -y
                                      or
apt-get  install wget unzip curl openssl build-essential libgd-dev libssl-dev libapache2-mod-php php-gd php apache2 -y


## Download Nagios Core Setup files from github(need updated version)

wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.4.6.tar.gz


## Extract the downloaded files

tar -zxvf nagios-4.4.6.tar.gz

## Navigate to the setup directory

cd nagios-4.4.6


## Run the Nagios Core configure script

./configure

## Compile the main program and CGIs
make all

## Make and install group and user

make install-groups-users

## Add www-data directories user to the Nagios group

usermod -a -G nagios www-data

## Install Nagios

make install

## Initialize all the installation configuration scripts

make install-init

## Install and configure permissions on the configs directory

make install-commandmode

## Install sample config files

make install-config

## Install apache files

make install-webconf

## Enable apache rewrite mode

 a2enmod rewrite

## Enable CGI config

 a2enmod cgi

## Restart the Apache service

systemctl restart apache2

## Create a user and set the password when prompted

 htpasswd -c /usr/local/nagios/etc/htpasswd.users username

****2. Install Nagios Plugins****

## Download the Nagios Core plugin ( install latest version plugins )

cd ~/        (GO HOME DIR)

and then type below command 

wget https://nagios-plugins.org/download/nagios-plugins-2.3.3.tar.gz

## Extract the downloaded plugin

sudo tar -zxvf nagios-plugins-2.3.3.tar.gz

## Navigate to the plugins' directory

cd nagios-plugins-2.3.3/

## Run the plugin configure script (nagios=group-name)

sudo ./configure --with-nagios-user=nagios --with-nagios-group=nagios


## Compile Nagios Core plugins

sudo make


## Install the plugins

sudo make install

****3.  Verify Nagios Configuration****

## Verify the Nagios Core configuration

sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg

## Start the Nagios service

 sudo systemctl start nagios

## Enable Nagios service to run at system startup

sudo systemctl enable nagios


****4. Access Nagios Web Interface****

# Open your web browser and access apache2 web interface via the URL http://ServerIP

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/d27ea317-6c50-4b98-83b0-8354c23975e0)


# Open your web browser and access Nagios web interface via the URL http://ServerIP/nagios   or  if you are using Nagios4 use http://ServerIP/nagios4

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/732188cb-0934-4b7d-9348-1f212109d86f)



                                                  ************  👍 NOTE ( ALERT )  ************

# If you face an error like unable to get Process or status not running ( if you click on any file and it will download in CGi format)

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/b5ee4640-8fae-4303-8f6f-724581873c0c)


# **You must follow below step's:**

GO to nagios.cfg file and open in nano editor :
 👍 nano root/download/nagios/t/etc/nagios.cfg


## if you cannot find file use will use below command
**find / -name "nagios.cfg"**

For example
 👍 find / -name "filename.extension"

## if you cannot find in file use  crtl+w in nano editor

     **minimal.cfg**   replace with   **cgi.cfg **


                      
**----------------------or------------------------ **




if you facing still any issue you will check the logs

**check your Log's :**
👍 tail /var/log/httpd/error_log   


**On Remote Linux System**
Nagios Remote Plugin Executor (abbreviated as NRPE) plugin allows you to monitor applications and services running on remote Linux / Windows hosts. This NRPE Add-on helps Nagios to monitor local resources like CPU, Memory, Disk, Swap, etc. of the remote host


## Install NRPE Add-on & Nagios Plugins

sudo apt update
sudo apt install -y nagios-nrpe-server nagios-plugins


## **Configure NRPE Add-on**
Modify the NRPE configuration file to accept the connection from the Nagios server, Edit the /etc/nagios/nrpe.cfg file

sudo nano /etc/nagios/nrpe.cfg

**open it **
### Add the Nagios servers IP address, separated by comma like below
allowed_hosts=192.168.0.10(nagios localhost IP)




## Configure Nagios Checks
The /etc/nagios/nrpe.cfg file contains the basic commands to check the attributes (CPU, Memory, Disk, etc.architecure) and services (HTTP, FTP, etc.) on remote hosts.


Below command lines let you monitor logged in users, system load, root filesystem usage, swap usage and the total number of the process with the help of Nagios plugins.




👍 sudo nano /etc/nagios/nrpe.cfg

## # COMMAND DEFINITIONS

👍 command[check_users]=/usr/lib/nagios/plugins/check_users -w 5 -c 10
👍 command[check_load]=/usr/lib/nagios/plugins/check_load -w 15,10,5 -c 30,25,20
👍 command[check_root]=/usr/lib/nagios/plugins/check_disk -w 20% -c 10% -p /
👍 command[check_swap]=/usr/lib/nagios/plugins/check_swap -w 20% -c 10%
👍 command[check_total_procs]=/usr/lib/nagios/plugins/check_procs -w 150 -c 200

### ### In the above command definition -w stands for warning and -c stands for critical.


**Test Nagios Checks**
For example, execute the below command in another terminal to see the check result.

**Run the below command**

👍  /usr/lib/nagios/plugins/check_procs -w 200 -c 250

Output should be in this format 👍 PROCS WARNING: 190 processes | procs=190;150;200;0;

### finally Restart the NRPE:


sudo systemctl restart nagios-nrpe-server

## Firewall
Configure the firewall so that the Nagios server can able to reach the NRPE server running on a remote Linux host. Run these commands on a remote Linux machine.

**FirewallD**

firewall-cmd --permanent --add-port=5666/tcp
firewall-cmd --reload

**IP Tables**

iptables -I INPUT -p tcp --dport 5666 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
iptables -I OUTPUT -p tcp --sport 5666 -m conntrack --ctstate ESTABLISHED -j ACCEPT
/etc/init.d/iptables save



# NOW On Nagios Server
### Install NRPE plugin
This NRPE plugin provides check_nrpe plugin which contacts the NRPE server on remote machines to check the services or resource.

**Open nagios machine command line**

 sudo apt install -y nagios-nrpe-plugin

## Edit Configuration

Edit the Nagios configuration file to include all .cfg files inside the /usr/local/nagios/etc/servers director
sudo cd   /usr/local/nagios/etc/servers


**Create a configuration directory.**

👍 sudo mkdir /usr/local/nagios/etc/servers

👍** Note:** if there is no server name dir use mkdir to make it at above  mention path

**open the nagios.cfg file**

sudo nano /usr/local/nagios/etc/nagios.cfg

## **uncomment the below line**

 👍 cfg_dir=/usr/local/nagios/etc/servers

**Add Command Definition**
Now it’s time to configure the Nagios server to monitor the remote client machine, and You’ll need to create a command definition in Nagios object configuration file to use the check_nrpe plugin.

### Open the commands.cfg file.

sudo nano  /usr/local/nagios/etc/objects/commands.cfg

**Add the following Nagios command definition to the file.**
# .check_nrpe. command definition

define command {

command_name  check_nrpe

command_line  /usr/lib64/nagios/plugins/check_nrpe -H $HOSTADDRESS$ -t 30 -c $ARG1$

}

**Add a Linux host to Nagios server**
### Create a client configuration file 
/usr/local/nagios/etc/servers/client.cfg   to define the host and service definitions of remote Linux host.


sudo nano /usr/local/nagios/etc/servers/client.cfg 

**Copy the below content to the above file.**

You can also use the following template and modify it according to your requirements. The following template is for monitoring logged in users, system load, disk usage (/ – partition), swap, and total process.



define host {
            use                       linux-server

            host_name               client.itzgeek.local

            alias                   client.itzgeek.local

            address                 192.168.0.20(linux machine IP)
}

define hostgroup {
            hostgroup_name          linux-server

            alias                   Linux Servers

            members                 client.itzgeek.local

}

define service {
            use                         local-service

            host_name               client.itzgeek.local

            service_description     SWAP Uasge

            check_command           check_nrpe!check_swap    
                     
}

define service {
            use                        local-service

            host_name               client.itzgeek.local

            service_description     Root / Partition

            check_command           check_nrpe!check_root   
                      
}

define service {
            use                        local-service

            host_name               client.itzgeek.local

            service_description     Current Users

            check_command           check_nrpe!check_users
                        
}

define service {
            use                        local-service

            host_name               client.itzgeek.local

            service_description     Total Processes

            check_command           check_nrpe!check_total_procs  
                
}

define service {
            use                     local-service

            host_name               client.itzgeek.local

            service_description     Current Load

            check_command           check_nrpe!check_load

}

**Verify Nagios for any errors.**

/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg



**Restart nagios:**

sudo systemctl restart nagios



![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/328b5e2d-a45c-43c1-9bb8-7ed0c73c9121)




### Within a minute, you should start seeing the status on the services page.

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/9f1c9588-d61a-47ac-9e1a-b16937cc0ec7)


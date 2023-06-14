**How to Install pnp4nagios to Display Graphics in Nagios?**


There are several plugins that we can install to display graphics in Nagios but in this article, we will discuss the pnp4nagios plugin. PNP4Nagios is an addon for the Nagios Network Monitoring System and provides easy-to-use, easy-to-configure RRDTools-based performance charts fed by the performance data output of the Nagios Plugins

# 1. Install the packages

## We must install the dependencies packages by typing the below command:

* sudo add-apt-repository ppa:ondrej/php

* sudo apt update

* sudo apt install php5.6 php5.6-cli php5.6-common php5.6-gd php5.6-xml rrdtool librrdp-perl

* php5.6 -v

* cd /tmp

* wget -O pnp4nagios.tar.gz https://github.com/lingej/pnp4nagios/archive/0.6.26.tar.gz

* tar xzf pnp4nagios.tar.gz

* cd pnp4nagios-0.6.26/

* ./configure --with-httpd-conf=/etc/apache2/sites-enabled

* make all

* make fullinstall

* make install-webconf

* make install-config

* make install-init

* systemctl daemon-reload

* systemctl restart apache2


## 2. Go to pnp4nagios page

## Open your browser and type the URL:
http://your_ip_server/pnp4nagios


![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/e9b2aba0-d0c9-4ece-b935-861f0e71c779)







**if your Php version is lower then 7.4 you must follow below commands and tricks**


**# Method 1st**

to Downgrade existing php version (use -v for version for example my version is 7.0 move to 5.6)  :

* php -v
* sudo apt update
* sudo apt install software-properties-common
* sudo add-apt-repository ppa:ondrej/php
* sudo apt update
* sudo apt install php5.6 php5.6-cli php5.6-common php5.6-mysql php5.6-mbstring php5.6-gd php5.6-intl php5.6-xml php5.6-zip
* php -v
* sudo a2dismod php7.0 ; sudo a2enmod php5.6 ; sudo service apache2 restart


**# Method 2nd**



Now, type the below command to delete the pnp4nagios install file:

rm -f /usr/local/pnp4nagios/share/install.php 


Go to the pnp4nagios page again, and here is the normal appearance of the pnp4nagios page:

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/989bad6f-3f58-44c0-9403-3544c40eb36d)


If you have a pnp4nagios page like the picture above, then you just need to integrate pnp4nagios with Nagios. But if you don’t have the pnp4nagios page view as above, then you have to change the pnp4nagios configuration based on the error that arises. I encountered 3 errors while installing pnp4nagios and here are the solutions:

**# Error**

a. Error of get_magic_quotes_runtime()

**If you get an error like this:**

## Function get_magic_quotes_runtime() is deprecated

 

### on your pnp4nagios page like the below image:


![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/03487287-2a35-492b-8d7a-029b8efc0312)


                       OR

**### Call to undefined function get_magic_quotes_runtime()**

### on your pnp4nagios page like the below image:

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/a1b03c10-06c8-41b5-a840-5432bdf6fd05)


**# solution  **


### To solve the problem, 

## open sudo nano /usr/local/pnp4nagios/lib*/kohana/system/libraries/Input.php 


                                       ** There is code like this**


### if (get_magic_quotes_runtime())
### {
### set_magic_quotes_runtime(0);

### ..................................

###  // magic_quotes_gpc is enabled
### if (get_magic_quotes_gpc())
### ..................................

### .................................. http://php.net/magic_quotes');
### }


                        
##                                        ** convert it into  **



### if (version_compare(PHP_VERSION, '5.3.0', '<')) {
### if (get_magic_quotes_runtime())
### {
### set_magic_quotes_runtime(0);

### ..................................

###  // magic_quotes_gpc is enabled
### if (get_magic_quotes_gpc())
### ..................................

### .................................. http://php.net/magic_quotes');
### }

### }




Refresh your pnp4nagios page and see what happens on the page.

if you see more error like below 

**### b. Error of sizeof()**

### If you get an error on the pnp4nagios page like this:

### sizeof(): Parameter must be an array or an object that implements Countable

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/12f46ac8-cb81-4079-ad67-6766d7e0f983)


To solve the problem,

sudo nano usr/local/pnp4nagios/share/application/models/data.php file from:

###           if(sizeof($pages)>0){
   

                    **convert into**

           ###  if(is_array($pages) && sizeof($pages) > 0 ){




I see in this file there are 2 scripts starting with if(sizeof($pages), so you have to replace those two parts with the above. After that, refresh your pnp4nagios page and see what happens on the page.




**## ### c. Error of json**

### If you get the errors like this:

### Deprecated: Methods with the same name as their class will not be constructors in a future version of PHP; Services_JSON has a deprecated constructor in /usr/local/pnp4nagios/share/application/lib/json.php on line 115

### Deprecated: Methods with the same name as their class will not be constructors in a future version of PHP; Services_JSON_Error has a deprecated constructor in /usr/local/pnp4nagios/share/application/lib/json.php on line 781

### Deprecated: Methods with the same name as their class will not be constructors in a future version of PHP; Services_JSON_Error has a deprecated constructor in /usr/local/pnp4nagios/share/application/lib/json.php on line 795

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/c7de22ad-8a64-4c3c-88fa-cfdbb67b5171)




### The solution to this problem is to change in
### sudo nano /usr/local/pnp4nagios/share/application/lib/json.php file from:

### class Services_JSON

                 **convert into**

### class __Services_JSON
 

Refresh your pnp4nagios page and see what happens on the page.

 

# **3. Change nagios.cfg file**

### Next, we will change nagios.cfg file. If you use CentOS, copy the commands below:
 
* cp  /usr/local/nagios/etc/nagios.cfg  /usr/local/nagios/etc/nagios.cfg.ori

* sudo sh -c "sed -i 's/process_performance_data=0/process_performance_data=1/g' /usr/local/nagios/etc/nagios.cfg"

* sudo sh -c "sed -i 's/#host_perfdata_file=/host_perfdata_file=/g' /usr/local/nagios/etc/nagios.cfg"

* sudo sh -c "sed -i 's/^host_perfdata_file=.*/host_perfdata_file=\/usr\/local\/pnp4nagios\/var\/service-perfdata/g' /usr/local/nagios/etc/nagios.cfg"

* sudo sh -c "sed -i 's/^#host_perfdata_file_template=.*/host_perfdata_file_template=DATATYPE::HOSTPERFDATA\\\\tTIMET::\$TIMET\$\\\\tHOSTNAME::\$HOSTNAME\$\\\\tHOSTPERFDATA::\$HOSTPERFDATA\$\\\\tHOSTCHECKCOMMAND::\$HOSTCHECKCOMMAND\$\\\\tHOSTSTATE::\$HOSTSTATE\$\\\\tHOSTSTATETYPE::\$HOSTSTATETYPE\$/g' /usr/local/nagios/etc/nagios.cfg"



* sudo sh -c "sed -i 's/#host_perfdata_file_mode=/host_perfdata_file_mode=/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/^#host_perfdata_file_processing_interval=.*/host_perfdata_file_processing_interval=15/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/^#host_perfdata_file_processing_command=.*/host_perfdata_file_processing_command=process-host-perfdata-file-bulk-npcd/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/#service_perfdata_file=/service_perfdata_file=/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/^service_perfdata_file=.*/service_perfdata_file=\/usr\/local\/pnp4nagios\/var\/service-perfdata/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/^#service_perfdata_file_template=.*/service_perfdata_file_template=DATATYPE::SERVICEPERFDATA\\\\tTIMET::\$TIMET\$\\\\tHOSTNAME::\$HOSTNAME\$\\\\tSERVICEDESC::\$SERVICEDESC\$\\\\tSERVICEPERFDATA::\$SERVICEPERFDATA\$\\\\tSERVICECHECKCOMMAND::\$SERVICECHECKCOMMAND\$\\\\tHOSTSTATE::\$HOSTSTATE\$\\\\tHOSTSTATETYPE::\$HOSTSTATETYPE\$\\\\tSERVICESTATE::\$SERVICESTATE\$\\\\tSERVICESTATETYPE::\$SERVICESTATETYPE\$/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/#service_perfdata_file_mode=/service_perfdata_file_mode=/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/^#service_perfdata_file_processing_interval=.*/service_perfdata_file_processing_interval=15/g' /usr/local/nagios/etc/nagios.cfg"


* sudo sh -c "sed -i 's/^#service_perfdata_file_processing_command=.*/service_perfdata_file_processing_command=process-service-perfdata-file-bulk-npcd/g' /usr/local/nagios/etc/nagios.cfg"




**# 4. Integrate pnp4nagios with Nagios**

### After that, we want to integrate pnp4nagios with Nagios. You can choose the method you use to integrate pnp4nagios with Nagios from the 3 methods below:



## 1. Configure the commands.cfg file

Next, we configure 
### sudo nano /usr/local/nagios/etc/objects/commands.cfg file by adding the below scripts:

define command {
    command_name    process-service-perfdata-file-bulk-npcd

    command_line    /bin/mv /usr/local/pnp4nagios/var/service-perfdata /usr/local/pnp4nagios/var/spool/service-perfdata.$TIMET$

    }

define command {
    command_name    process-host-perfdata-file-bulk-npcd

    command_line    /bin/mv /usr/local/pnp4nagios/var/host-perfdata /usr/local/pnp4nagios/var/spool/host-perfdata.$TIMET$

    }


### 2. Restart the services

After that, restart the services by typing the below commands:
* systemctl enable npcd.service

* systemctl start npcd.service

* systemctl restart httpd.service

* /usr/local/pnp4nagios/bin/npcd -d -f /usr/local/pnp4nagios/etc/npcd.cfg

* /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg

* systemctl restart nagios.service


### 3. Change the templates.cfg file

After that, go to
##  sudo nano /usr/local/nagios/etc/objects/templates.cfg file and add the below scripts:

define host {
        name               host-pnp

       action_url       /pnp4nagios/index.php/graph?host=$HOSTNAME$&srv=_HOST_

         register          0 

}

define service {

       name               service-pnp

       action_url          /pnp4nagios/index.php/graph?host=$HOSTNAME$&srv=$SERVICEDESC$

        register               0

}




In the same file, update the generic-host and generic-service templates to include these templates. Here is how they should look:

 define host{
       name                          generic-host       ; The name of this host template
       use                           host-pnp
       notifications_enabled         1                  ; Host notifications are enabled


}

define service{
       name                          generic-service    ; The 'name' of this service template
       use                           service-pnp
       active_checks_enabled         1                  ; Active service checks are enabled
}

## Restart Nagios by typing:

**/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg**

**systemctl restart nagios**


Next, access Nagios in the Hosts section and there will be a display like this:

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/ca940fda-30c2-4518-adda-b7ae42f0f621)


when you click on graph logo  
 From the picture above, we can see there is an icon in the red box and if you click the icon, there will be a display like this:

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/b5db0f14-2e94-4ea3-9349-fff7959e4903)



And if you access to Services section in Nagios, you can see there are icons in the services like in the below image:



![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/f0e2aa00-be30-4c1e-96d7-d8a1a4e667c5)


From the two pictures above we see only localhost is getting graphics from pnp4nagios while for vps1 host it is not getting graphics. So, if we want to display graphics for vps1, we must configure

## sudo nano  /usr/local/nagios/etc/objects/vps1/hosts-service-template.cfg 
 In the file, we add the script:

**use       host-pnp**


in the host section in the file and we add the script:

**use     service-pnp**


in the service section in the file. Please look at the image below:

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/77ddf95d-403a-430f-b332-660cebe6e9bd)


After that, we run the commands below:

* systemctl restart npcd.service 

* systemctl restart httpd.service 

* /usr/local/pnp4nagios/bin/npcd -d -f /usr/local/pnp4nagios/etc/npcd.cfg 

* /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg 

* systemctl restart nagios.service


Wait for a few minutes and then go to Nagios in the Hosts section. We should see the display as in the image below:
![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/4e00c44c-d360-4326-a1a8-03f49d71909b)

And if we go to the Services section, we can see many icons will display in the vps1:


![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/c1c7f9a5-699b-417f-934d-5debfd460aeb)

And if we go to the Services section, we can see many icons will display in the vps1:


#                                                  **Note**

If you want to reset the pnp4nagios graph so go to /usr/local/pnp4nagios/var/perfdata/ folder. In that folder, you can see several folders representing the hosts on your Nagios. For example, you want to reset the pnp4nagios graphic for the vps1 host, then you go to the vps1 folder and then you can delete all the files in that folder or if you want it faster, you can use the following command:

**rm -rf /usr/local/pnp4nagios/var/perfdata/vps1/***
 

After that rrd will appear automatically so that the pnp4nagios graph will appear in the browser.

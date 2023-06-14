**ADDING A REMOTE WINDOWS BOX TO NAGIOS SERVER**

we installed and configured the Nagios server. In this article, we will go a step further and add a Windows host to the Nagios Core server for monitoring.

### Step 1: we will start by downloading and installing nsclient++

https://nsclient.org/download/0.5.2/#0.5.2.39

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/5ff934b0-8ad9-4e34-bea5-e8336da0900a)


Enter the IP address of the Nagios Core server in the Allowed hosts box (nagios core localhost IP)
And blank the Password box and tick on all checkbox except passwords 


![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/4ea105e4-02e8-4690-8f32-f132bc97b0c7)


### Step 2: We will add the windows box by adding an entry to the **windows.cfg** 
file located at (on the Nagios server): /usr/local/nagios/etc/objects


### 👍 use nano editor 
nano  /usr/local/nagios/etc/objects/windows.cfg



define host {
use                    windows-server

host_name               winserver

alias                   winserver

address                 192.168.0.103(your window ip)

notification_interval   1

notification_options    d,u,r,f,s

check_interval          1

retry_interval          1

contact_groups          admins

notifications_enabled   1

notification_period     24x7


}


## By default, Nagios comes with the following windows services enabled 
**nano /usr/local/nagios/etc/objects/windows.cfg**
you can also add any service you wish to monitor (for the purpose of this article we will stick with these default services):

define service {

    use                    generic-service

    host_name              winserver

    service_description    NSClient++ Version

    check_command          check_nt!CLIENTVERSION

}

define service {

     use                   generic-service

     host_name             winserver

     service_description   Uptime

     check_command         check_nt!UPTIME

}

define service {
     use                     generic-service

     host_name               winserver

     service_description     CPU Load

     check_command           check_nt!CPULOAD!-l 5,80,90

}

define service {
     use                     generic-service

     host_name               winserver

     service_description     Memory Usage

     check_command           check_nt!MEMUSE!-w 80 -c 90
}



### After you are done, save the changes and exit.
 **Explanation of the various parameters:**

* **host_name**= A short name used to identify the host

* **notification_interval**= the number of “time units” to wait before re-notifying a contact that this service is still down or unreachable. This value is in minutes

* **notification_options**= Used to determine when notifications for the host should be sent out. Valid options are a combination of one or more of the following: d = send notifications on a DOWN state, u = send notifications on an UNREACHABLE state, r = send notifications on recoveries (OK state), f = send notifications when the host starts and stops flapping, and s = send notifications when scheduled downtime starts and ends

* **check_interval**= Used to define the number of “time units” to wait before scheduling the next “regular” check of the service. “Regular” checks are those that occur when the service is in an OK state or when the service is in a non-OK state, but has already been rechecked max_check_attempts number of times
* **retry_interval**= used to define the number of “time units” to wait before scheduling a re-check of the service

* **contact_groups**= This is a list of the short names of the contact groups that should be notified whenever there are problems (or recoveries) with this service. Multiple contact groups should be separated by commas

* **notifications_enabled**= used to determine whether or not notifications for a host or service are enabled. Values: 0 = disable host notifications, 1 = enable host notifications.

* **notification_period**= used to specify the short name of the time period during which notifications of events for this service can be sent out to contacts. No service notifications will be sent out during times which is not covered by the time period

### Step 3: Next, still on the Nagios server, open nagios.cfg located at: /usr/local/nagios/etc/

👍 nano /usr/local/nagios/etc/nagios.cfg

**Uncomment the line below by removing the # sign and save the changes.**
### cfg_file=/usr/local/nagios/etc/objects/windows.cfg

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/15ee4ff8-647f-45c0-a2b8-2a443a135794)

### Step 4: Restart the Nagios service

systemctl restart nagios.service or systemctl restart nagios




**now go to your windows OS(  C:drive )**
## **Modify the nsclient.ini file located at C:\Program Files\NSClient++**

Undocumented section
[/settings/default]

PASSWORD - Password used to authenticate against server

password = time

* ALLOWED HOSTS - A comaseparated list of allowed hosts. You can use netmasks (/ syntax) or * to create ranges.
* allowed hosts = 192.168.0.11
* port = 12489

* Undocumented section
* [/modules]

* CheckSystem - Various system related checks, such as CPU load, process state, service state memory usage and PDH counters.
* CheckSystem = 1

* NSClientServer - A server that listens for incoming check_nt connection and processes incoming requests.
* NSClientServer = 1

*  CheckExternalScripts - Execute external scripts
* CheckExternalScripts = 1

*  CheckHelpers - Various helper function to extend other checks.
* CheckHelpers = 1

* CheckEventLog - Check for errors and warnings in the event log.
* CheckEventLog = 1

* CheckDisk - CheckDisk can check various file and disk related things.
* CheckDisk = 1

* CheckNSCP - Use this module to check the healt and status of NSClient++ it self
* CheckNSCP = 1

* NRPEServer - A server that listens for incoming NRPE connection and processes incoming requests.
* NRPEServer = 1

* Undocumented section
* [/modules]

* Undocumented key
* CheckExternalScripts = 1

* Undocumented key
* CheckHelpers = 1

* Undocumented key
* CheckEventLog = 1

* Undocumented key
* CheckNSCP = 1

* Undocumented key
* CheckDisk = 1

* Undocumented key
* CheckSystem = 1

* Undocumented key
* NSClientServer = 1

* Undocumented key
* NRPEServer = 1


### Step 6: Allow port 12489 through the windows firewall


* Go to command line in ubuntu and check
 👍 Ufw status

*  if firewall is off ok otherwise allow 
 👍  ufw enable 

* ufw allow port 12489  and again check port allow or not 
 👍 ufw status 


### Step 7: restart the NSClient++ Monitoring Agent service


**Go to Search tab in window OS search services open it and find NSclient ++**

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/f4a432ee-401a-470f-b9a4-4661f0f9d75c)


**go to properties and click on  LOG ON  allow below :**

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/f32d6e27-3b93-41d4-a0e4-7d1503066c29)


now We have successfully configured the windows box to be monitored by the Nagios server.

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/fc0e59ca-7816-4261-8fa1-191579b44fdd)






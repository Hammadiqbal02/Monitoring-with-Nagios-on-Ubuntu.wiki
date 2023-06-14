**Slack Integration for Alerts and Notifications**

Next is the integration of slack to collect notifications from nagios regarding the servers and services in a more user friendly and easily accessible method. For the purpose, follow the provided steps:


Make a Slack Workspace and create two channels
Copy paste the provided link in your favorite browser:

**https://slack.com/apps/A0F81R747-nagios?tab=more_info**

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/27a5d72b-4adb-4116-90a6-0cde7792f0c7)


**sign in to slack with new workspace or use existing workspace **


* Proceed by clicking on "Sign In to Install" 
* Upon signing in, it will appear with "Add to Slack" indication 
* Further, click on "Add Nagios integration" 
* Follow the provided guidelines on the "Setup Instructions" page to configure your slack channel with nagios to receive alerts.
* Important: Remember to verify "Paths" and "Channel names" you are providing to fetch files and push notifications respectively.

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/246b122d-b7a9-4931-86d9-06afa48e6ca2)


**After create/choose workspace you will click on add to slack**
![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/636be6f5-3c91-48aa-a356-57b6383d1b91)

### click on ADD to integration 

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/b49bf874-5bf3-4a51-9c44-64b0b96e8eb9)

**a page will appear with all instruction to add integration alert with nagios as below mention**

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/8b298659-91dc-4ece-b0ba-4e35bdfa33da)


**# Setup Instructions**
Here are the steps necessary to setup the Nagios integration.


**Use of the Nagios integration requires installing and configuring our Nagios plugin. To do so, follow these steps:**
**Install the necessary perl modules with**

* sudo apt-get install libwww-perl libcrypt-ssleay-perl

**Download the plugin and move it into place:**
* wget https://raw.github.com/tinyspeck/services-examples/master/nagios.pl
* cp nagios.pl /usr/local/bin/slack_nagios.pl
* chmod 755 /usr/local/bin/slack_nagios.pl


###  Edit the **slack_nagios.pl**, find the **$opt_domain** and **$opt_token** variables, and set them to:

**my $opt_domain = "contour-s21123002.slack.com"; # Your team's domain**
**my $opt_token = "PUPJ48NwfChgT8odgU17v4vwfwf"; # The token from your Nagios services page**


### Configure Nagios to use the plugin by creating a **slack_nagios.cfg** file alongside the rest of your Nagios configs.




* define contact {
      contact_name                             slack

      alias                                    Slack

      service_notification_period              24x7

      host_notification_period                 24x7

      service_notification_options             w,u,c,r

      host_notification_options                d,r

      service_notification_commands            notify-service-by-slack

      host_notification_commands               notify-host-by-slack

}

### Verify: see define command check your path and confirm it it on your right place and also check channel name is same as made in work space #alerts #ops name 
![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/8d25a193-5734-4f3a-b5e5-b9ac2b635c58)


* define command {

      command_name notify-service-by-slack

      command_line /usr/local/bin/slack_nagios.pl -field slack_channel=#alerts -field HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" -field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"

}

* define command {

      command_name notify-host-by-slack

      command_line /usr/local/bin/slack_nagios.pl -field slack_channel=#ops -field HOSTALIAS="$HOSTNAME$" -field HOSTSTATE="$HOSTSTATE$" -field HOSTOUTPUT="$HOSTOUTPUT$" -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}



Customize the slack_channel command options to specify the channel(s) where you would like alerts to be sent.
### **Tell Nagios to use your new Slack contact group by editing your Nagios contacts.cfg fil**

* define contactgroup {

  contactgroup_name admins

  alias             Nagios Administrators

  members           root,slack

}
### **ensure that enable_environment_macros=1 is set in your main nagios.cfg**



**Restart Nagios and wait for some alerts!**

![image](https://github.com/Hammadiqbal02/Monitoring-with-Nagios-on-Ubuntu/assets/136422749/26ef6cc0-dcf0-40b2-8fde-43c992795f03)

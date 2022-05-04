## Installation Steps
```sh
sudo apt-get update
```
Setup Screen and Git
```sh
sudo apt-get install screen git -y
```
Use Screen to install the LEMP Stack
```sh
screen -S installer
```
Clone the repo at the specified path (The path is important!)
```sh
sudo git clone https://github.com/noamanahmed/lemp /opt/lemp
```
Edit the install.sh script.
```sh
nano /opt/lemp/install.sh
```
Add your public key here. This step is must as in future you might loose access to your VM if you are accessing it using password based authentication as I will be soon disabling it and root login by default.
```sh
nano /opt/lemp/templates/ssh/.ssh/authorized_keys
nano /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys
```
If you don't want to add your public key then you MUST remove my public key as it is currently in this repo. Its better to empty the files using this command
```sh
rm /opt/lemp/templates/ssh/.ssh/authorized_keys
rm /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys
touch /opt/lemp/templates/ssh/.ssh/authorized_keys
touch /opt/lemp/templates/jailed_ssh/.ssh/authorized_keys
```
When done with the configuration run the installer.Change the default_site and example.com according to your settings.
```sh
/opt/lemp/install.sh -u default_site -h hostname.example.com
```
Here is the full command if your are interested. I highly recommend using uptime robot
```sh
/opt/lemp/install.sh -u default_site -h hostname.example.com --without_nginx --without_mysql --without_php --without_mongodb --without_nvm --without_proftpd --without_letsencrypt --without_redis --without_docker --without_composer --without_java --without_meilisearch --with_jenkins --without_jailkit --without_scripts --without_hostname_site --without_phpmyadmin --without_postgres --with_elk --with_kafka --with_rabbitmq --with_netdata --with_sentry --with_glitchtip --without_monit --without_kernel --with_mailhog --slack_notification_webhook https://hooks.slack.com/services/XXXXXXX/XXXXXX/XXXXXXXXXX --uptime_robot_key YOUR_MAIN_API_KEY              
```

Now exit out of screen using Ctr/Cmd A + D. The script would install silently in the background. It generally took a 60 minute installation time with a 1GB Virmach VPS 


## Read Me before Quick Start!
- Make sure the installer has completed to avoid any hiccups.
- Update the current bash shell using source ~/.profile or exit/logout and login again. If you are logging in again,then make sure you are using the correct SSH port which is NOT 22 but would have been changed to 6000.
- The installer outputs a log file location in /tmp path. Its best to review it and see if everything went well
- All most all of the sites (PHP,Python,NodeJS etc) comes with a basic setup to make sure everyhing went well 
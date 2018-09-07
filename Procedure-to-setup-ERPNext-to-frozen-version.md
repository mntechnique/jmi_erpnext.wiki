> 1. sudo apt-get install python-minimal

> 2. sudo nano /etc/hosts

it will ask for erp_jmi password
	It looks like this

127.0.0.1       localhost <br>
127.0.1.1       ubuntu14


> - ADD HOST NAME IN THE FIRST LINE NEXT TO localhost <br>

> 127.0.0.1       localhost **ubuntu16.is.cc** ('ubuntu16.is.cc' is your hostname) <br>
> 127.0.1.1       ubuntu14

> ctrl+x 'Y' SAVE



> 3. sudo apt-get install build-essential python-setuptools

> 4. wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py


> 5. sudo python -m easy_install --upgrade pyOpenSSL

6. now log in as root>

> cd /etc/fail2ban/jail.d/ <br>
ls <br>
there are two files open 'defaults-debian.conf'

> nano defaults-debian.conf

file contains:

> [sshd] <br>
> enabled = true <br>

> Comment these lines <br>

ctrl+x 'Y' SAVE <br>

> 7. sudo service fail2ban stop
> 8. sudo service fail2ban start
> 9. sudo service fail2ban status

> you will find the status RUNNING

> 10. sudo service mysql status
> 11. sudo service mysql restart
> 12. sudo service mysql status

> the status is RUNNING

> 13. sudo python install.py --production --user erp_jmi


14. Add remote: 
	Go into your frappe-bench directory <br>

For Frappe:  <br>
>  cd apps/frappe <br>

> 	git remote add mnt https://github.com/mntechnique/frappe.git <br>
 	(This remote has a branch master-jmi which is at the freezed version of JMI barcodes) <br>
> 	git fetch mnt master-jmi:master-jmi <br>
> 	git checkout master-jmi <br>

For ERPNext:  <br>
> cd apps/erpnext <br>

> 	git remote add mnt https://github.com/mntechnique/erpnext.git <br>
 	(This remote has a branch master-jmi which is at the freezed version of JMI barcodes) <br>
> 	git fetch mnt master-jmi:master-jmi <br>
> 	git checkout master-jmi <br>

> 15. bench new-site jmibarcodes

16. Install ERPNext 
> 	bench --site jmibarcodes install-app erpnext

17. bench drop-site site1.local

18. in frappe-bench
>        bench use jmibarcodes

19. bench setup nginx

20. open browser, Run setup wizard

21. Custom app: 
> 	bench get-app https://github.com/mntechnique/jmi_erpnext.git

22. Install custom-app 
> 	bench --site jmibarcodes install-app jmi_erpnext

23. Update database 
	
> 	mysql -u root -p 'database_name' <~/Folder where database is stored/ <br>
	To find database name: bench --site jmibarcodes mysql  <br>
	[database_name] is in the square brackets, copy the name from there. <br>
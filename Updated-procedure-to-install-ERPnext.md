**1. sudo apt-get install python-minmal <br>**

**2. sudo nano /etc/hosts**

it will ask for erp_jmi password <br>
	It looks like this <br>

127.0.0.1       localhost  <br>
127.0.1.1       ubuntu14 <br>


**ADD HOST NAME IN THE FIRST LINE NEXT TO localhost**

**127.0.0.1       localhost ubuntu16.is.cc ('ubuntu16.is.cc' is you hostname)**  <br>
**127.0.1.1       ubuntu14**

ctrl+x 'Y' SAVE

**3. sudo apt-get install build-essential python-setuptools**

**4. wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py**

**5. pip install pyOpenssl **  <br>
	OR <br>
**   sudo python -m easy_install --upgrade pyOpenSSL**  <br>

(if it is installed by first command skip second)

6. now log in as root>

**cd /etc/fail2ban/jail.d/**
ls
there are two files open 'defaults-debian.conf'

**nano defaults-debian.conf**

file contains:

**[sshd]**
**enabled = true**

**Comment these lines **

ctrl+x 'Y' SAVE

7. sudo service fail2ban stop
8. sudo service fail2ban start
9. sudo service fail2ban status

> you will find the status RUNNING

10. sudo service mysql status
11. sudo service mysql restart
12. sudo service mysql status

> the status is RUNNING

13. sudo python install.py --production --user erp_jmi


14. Add remote: 
	Go into your frappe-bench directory 

For Frappe: 
	cd apps/frappe 

	git remote add mnt https://github.com/mntechnique/frappe.git 
		(This remote has a branch master-jmi which is at the freezed version of JMI barcodes) 
	git fetch mnt master-jmi:master-jmi 
	git checkout master-jmi 

For ERPNext: 
	cd apps/erpnext 

	git remote add mnt https://github.com/mntechnique/erpnext.git 
		(This remote has a branch master-jmi which is at the freezed version of JMI barcodes) 
	git fetch mnt master-jmi:master-jmi 
	git checkout master-jmi

15. bench new-site jmibarcodes

16. Install ERPNext 
	bench --site jmibarcodes install-app erpnext

17. bench --site jmibarcodes migrate

17. bench drop-site site1.local

18. bench setup nginx

(You will only see this message :
Port configuration list:

Site jmibarcodes assigned port: 80
)

19. sudo service nginx reload

20. bench setup supervisor

21. bench use jmibarcodes

22. Run setup wizard

( IF 'tabitem.total_projected_qty error comes: Simply run this in frappe-bench

bench run-patch erpnext.patches.v7_0.repost_bin_qty_and_item_projected_qty 
and
bench --site jmibarcodes migrate

)

23. Custom app: 
	bench get-app https://github.com/mntechnique/jmi_erpnext.git

24. Install custom-app 
	bench --site jmibarcodes install-app jmi_erpnext

25. Update database 
	
	mysql -u root -p 'database_name' <~/Folder where database is stored/ 
	To find database name: bench --site jmibarcodes mysql 
	[database_name] is in the square brackets, copy the name from there.****
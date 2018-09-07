**1. sudo apt-get install python-minmal <br>**

**2. sudo nano /etc/hosts**

it will ask for erp_jmi password <br>
	It looks like this <br>

127.0.0.1       localhost  <br>
127.0.1.1       ubuntu14 <br>


**ADD HOST NAME IN THE FIRST LINE NEXT TO localhost**   <br>

**127.0.0.1       localhost ubuntu16.is.cc ('ubuntu16.is.cc' is you hostname)**  <br>
**127.0.1.1       ubuntu14**

ctrl+x 'Y' SAVE

**3. sudo apt-get install build-essential python-setuptools**  <br>

**4. wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py**

**5. pip install pyOpenssl **  <br>
	OR <br>
**   sudo python -m easy_install --upgrade pyOpenSSL**  <br>

(if it is installed by first command skip second)  <br>

**6. now log in as root** <br>

**cd /etc/fail2ban/jail.d/**   <br>
ls  <br>
there are two files open 'defaults-debian.conf'   <br>

**nano defaults-debian.conf**  <br>

file contains:

**[sshd]**
**enabled = true**

**Comment these lines **

ctrl+x 'Y' SAVE

7. sudo service fail2ban stop <br>
8. sudo service fail2ban start <br>
9. sudo service fail2ban status <br>

> you will find the status RUNNING

10. sudo service mysql status <br>
11. sudo service mysql restart <br>
12. sudo service mysql status <br>

> the status is RUNNING

**13. sudo python install.py --production --user erp_jmi**  <br>
 

**14. Add remote: **
	Go into your frappe-bench directory 

For Frappe: <br>
	cd apps/frappe  <br>

**	git remote add mnt https://github.com/mntechnique/frappe.git**  <br>
		(This remote has a branch master-jmi which is at the freezed version of JMI barcodes)  <br>
**	git fetch mnt master-jmi:master-jmi**  <br>
**	git checkout master-jmi**  <br>

For ERPNext:  <br>
	cd apps/erpnext  <br>

**	git remote add mnt https://github.com/mntechnique/erpnext.git ** <br>
		(This remote has a branch master-jmi which is at the freezed version of JMI barcodes)  <br>
**	git fetch mnt master-jmi:master-jmi ** <br>
**	git checkout master-jmi** <br>

**15. bench new-site jmibarcodes**

16. Install ERPNext 
**	bench --site jmibarcodes install-app erpnext**

**17. bench --site jmibarcodes migrate**

**17. bench drop-site site1.local**

**18. bench setup nginx**

(You will only see this message : <br>
Port configuration list: <br>

Site jmibarcodes assigned port: 80 <br>
)

19. sudo service nginx reload

20. bench setup supervisor

21. bench use jmibarcodes

22. Run setup wizard

**( IF 'tabitem.total_projected_qty error comes: Simply run this in frappe-bench** <br>

**bench run-patch erpnext.patches.v7_0.repost_bin_qty_and_item_projected_qty ** <br>
**and** <br>
**bench --site jmibarcodes migrate** <br>

**)**

23. Custom app: <br>
**	bench get-app https://github.com/mntechnique/jmi_erpnext.git** <br>

24. Install custom-app <br>
**	bench --site jmibarcodes install-app jmi_erpnext**

25. Update database <br> 
	
**	mysql -u root -p 'database_name' <~/Folder where database is stored/ **
	To find database name: bench --site jmibarcodes mysql 
	[database_name] is in the square brackets, copy the name from there.****
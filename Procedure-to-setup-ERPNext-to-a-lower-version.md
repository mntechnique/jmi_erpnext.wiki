Existing frappe, ERPNext versions <br>
ERPNext: v10.0.14 (master-jmi) <br>
Frappe Framework: v10.0.13 (master-jmi) <br>
JMI ERPNext: v0.0.1 (develop) <br>

Steps followed:

1. Install Python 2.7 <br>
>    sudo apt-get install python-minimal

2. Python setup tools <br>
>    sudo apt-get install build-essential python-setuptools

3. Download the install script <br>
>     wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py

4. Run the install script (This script will install the pre-requisites, install bench and setup an ERPNext site)
<br>>    sudo python install.py --production --user erp_jmi

5. Add remote: <br>
        Go into your frappe-bench directory <br>
* <b> For Frappe: </b>
	cd apps/frappe <br>
	> **git remote add mnt https://github.com/mntechnique/frappe.git**  <br>
		(This remote has a branch master-jmi which is at the freezed version of JMI barcodes) <br>
	> **git fetch mnt master-jmi:master-jmi** <br>
	> **git checkout master-jmi** <br>

* <b> For ERPNext: </b>
	cd apps/erpnext <br>
	> **git remote add mnt https://github.com/mntechnique/erpnext.git** <br>
		(This remote has a branch master-jmi which is at the freezed version of JMI barcodes) <br>
	> **git fetch mnt master-jmi:master-jmi** <br>
	> **git checkout master-jmi**

6. New site: <br>
	> bench new-site jmibarcodes

7. Install ERPNext <br>
	> bench --site jmibarcodes install-app erpnext

8. Run setup wizard

9. Custom app: <br>
	> bench get-app https://github.com/mntechnique/jmi_erpnext.git

10. Install custom-app <br>
	> bench --site jmibarcodes install-app jmi_erpnext

11. Update database <br>
	> mysql -u root -p 'database_name' <~/Folder where database is stored/ <br>
	To find database name: bench --site jmibarcodes mysql <br>
	[database_name] is in the square brackets, copy the name from there.

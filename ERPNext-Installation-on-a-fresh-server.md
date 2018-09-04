Existing frappe, ERPNext versions
ERPNext: v10.0.14 (master-jmi)
Frappe Framework: v10.0.13 (master-jmi)
JMI ERPNext: v0.0.1 (develop)

Steps followed:
1. Install Python 2.7 **sudo apt-get install python-minimal**

2. Python setup tools **sudo apt-get install build-essential python-setuptools**

3. Download the install script
   **wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py**

4. Run the install script for production setup
   **sudo python install.py --production --user erp_jmi**
   
   This script will install the pre-requisites, install bench and setup an ERPNext site

5. Add remote:
Go into your frappe-bench directory
**Frappe**
        cd apps/frappe
	**git remote add mnt https://github.com/mntechnique/frappe.git **
		(This remote has a branch  master-jmi which is at the freezed version of JMI barcodes)
	**git fetch mnt master-jmi:master-jmi**
	**git checkout master-jmi**

**ERPNext**
	cd apps/erpnext
**	git remote add mnt https://github.com/mntechnique/erpnext.git**
		(This remote has a branch master-jmi which is at the freezed version of JMI barcodes)
	**git fetch mnt master-jmi:master-jmi**
	**git checkout master-jmi**


6. New site:
	bench new-site jmibarcodes

7. Install ERPNext
	**bench --site jmibarcodes install-app erpnext**

8. Run setup wizard

9. Custom app:
	**bench get-app https://github.com/mntechnique/jmi_erpnext.git**

10. Install custom-app
	**bench --site jmibarcodes install-app jmi_erpnext**

11. Update database
	**mysql -u root -p 'database_name' <~/Folder where database is stored/**
	To find database name: bench --site jmibarcodes mysql
	[database_name] is in the square brackets, copy the name from there.


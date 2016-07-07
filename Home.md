##Installation

* Navigate to "Webmin - Webmin Configuration - Webmin Modules" in your Webmin control panel
* Check "From ftp or http URL" radio button and paste this https://github.com/Real-Gecko/filemin/raw/master/distrib/filemin-2.0.0.linux.wbm.gz
* If previous step did not work then download the file manually, navigate to "Webmin - Webmin Configuration - Webmin Modules", check "From uploaded file" radio button and select downloaded file.
* Click install module

## Update
As of version 1.1.0 Filemin automatically checks for udpate and offers to install it if available. However currently Webmin itself bundles outdated 0.9 branch of the module and new version of Filemin is always downgraded with Webmin update. To avoid the issue version 2.0.0 of Filemin install additional Filemin Updater module. Just click "Filemin Updater" option in "Others" menu of Webmin to reinstall Filemin.
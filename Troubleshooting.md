# The installation fails
* Check that you have full access rights to the project folder.
* Check that you meet [the system requirements](https://github.com/lamkhai/episerver/wiki/System-requirements).
* Check your SQL authentication settings as described in [SQL Server](https://github.com/lamkhai/episerver/wiki/Pre-installation-set-up#sql-server).
* Check your IIS settings so that they match those specified in [IIS settings](https://github.com/lamkhai/episerver/wiki/Pre-installation-set-up#iis-settings).
* Check the log files:
  ```
  Build\Logs\Build.log
  Build\Logs\Database.log
  Build\Logs\IIS.log
  ```
# The site does not start
* Check that the site is actually running by navigating to http://_yourdomainname_/episerver/cms.
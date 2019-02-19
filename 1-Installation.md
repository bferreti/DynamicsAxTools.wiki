## Installation

1. [Download scripts](https://github.com/bferreti/DynamicsAxTools/archive/master.zip)
2. Unblock zip file.

   ![](https://github.com/bferreti/Shared/blob/master/images/DynamicsAXTools/installation-01.png)

3. Extract all files.
4. Open file DynamicsAxTools.ps1 on Powershell ISE or right > click and Run with Powershell

   _Note: The user running the script must have access to create the database. If the user running the script does not have access to the database, the script allows to save the credential and it uses that script to get access to the database. However, the user running the script still need permission to run powershell scripts on the local machine._

5. If the database does not exist; it will open on the database tab.

   ![](https://github.com/bferreti/Shared/blob/master/images/DynamicsAXTools/installation-02.png)

6. Change the SQL Server name, database name (if needed) and click Create.

   ![](https://github.com/bferreti/Shared/blob/master/images/DynamicsAXTools/installation-03.png)

7. The Reports/Logs folder path can be changed on the Settings tab.
8. Save/Clear Credential – Saves username and encrypted password to the settings file.
9. Database Cleanup – Delete database records and shrink the file at the end.
10. Logs - Open Database Logs (3 days).



***
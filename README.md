# plsql_nshutibonheur_27367
1.Overview of Tasks

This assignment involved three main tasks:

  Creating a New Pluggable Database (PDB)
  
  Created a PDB named ru_pdb_27367.
  
  Created a user bonheur_plsqlauca_27367 to store class work.
  
  Verified the PDB status and opened it for use.
  
  Creating and Deleting a PDB
  
  Created another PDB named ru_to_delete_pdb_27367.

Opened it, verified it was listed, and then deleted it along with its datafiles.

Verified deletion to ensure the PDB was removed from the container.

Oracle Enterprise Manager (OEM) Dashboard

Configured OEM to access the database.

Logged in using bonheur_plsqlauca_27367.

Verified that the dashboard displayed the username and the PDB information.1. Overview of Tasks

This assignment involved three main tasks:

Creating a New Pluggable Database (PDB)

Created a PDB named ru_pdb_27367.

Created a user bonheur_plsqlauca_27367 to store class work.

Verified the PDB status and opened it for use.

Creating and Deleting a PDB

Created another PDB named ru_to_delete_pdb_27367.

Opened it, verified it was listed, and then deleted it along with its datafiles.

Verified deletion to ensure the PDB was removed from the container.

Oracle Enterprise Manager (OEM) Dashboard

Configured OEM to access the database.

Logged in using bonheur_plsqlauca_27367.

Verified that the dashboard displayed Notes / Issues Encountered

Issue 1: Unable to create user at first

Cause: Attempted to create the user in CDB$ROOT instead of the PDB.

Solution: Switched session to ru_pdb_27367 using:the username and the PDB information.
ALTER SESSION SET CONTAINER = ru_pdb_27367;

Then created the user and granted necessary privileges.

Issue 2: PDB not showing in OEM with new user

Cause: OEM shows only objects visible to the logged-in user. The new user had access only to its PDB.

Solution: Logged in to OEM as the new user — confirmed the PDB dashboard was visible. Logged in as SYSDBA to see all PDBs if needed.

Issue 3: Browser security warning accessing OEM

Cause: EM Express uses self-signed certificates.

Solution: Clicked “Advanced → Proceed anyway” in the browser.

Conclusion

All tasks were successfully completed:

ru_pdb_27367 was created and is functional.

Temporary PDB ru_to_delete_pdb_27367 was created and deleted as required.

OEM dashboard was configured and displays the username and PDB information.

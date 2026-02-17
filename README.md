# Oracle Pluggable Database Assignment II

Student ID: 29018
Name: Rene Christian UMUKUNZI
PDB Name: re_pdb_29018
User: rene_plsqlauca_29018

## Oracle Environment

- Oracle Database Version: Oracle 21c Express Edition (21.0.0.0.0)
- Operating System: Linux (Docker Container)
- Container Database: XE
- Host: Docker Container

## Task 1: Main PDB Creation

Created pluggable database re_pdb_29018 successfully.

Steps completed:
- Created PDB using FILE_NAME_CONVERT method
- Opened PDB in READ WRITE mode
- Created user rene_plsqlauca_29018 inside the PDB
- Granted CONNECT, RESOURCE, DBA privileges
- Granted UNLIMITED TABLESPACE privilege

Evidence: See screenshots/user_creation_and_verification*.png

## Task 2: Temporary PDB Creation and Deletion

Created and deleted temporary PDB re_to_delete_pdb_29018.

Steps completed:
- Created temporary PDB re_to_delete_pdb_29018
- Verified PDB existence in v$pdbs view
- Opened PDB in READ WRITE mode
- Closed PDB using CLOSE IMMEDIATE
- Dropped PDB completely with INCLUDING DATAFILES clause
- Confirmed deletion with verification query returning no rows

Evidence: See 1.screenshots/pdb_creation.png
              2.screenshots/temporary_pdb_and_open.png
              3.screenshots/deletio_and_verification.png

## Task 3: Oracle Environment Verification

Verified Oracle environment using SQL Developer with SYSDBA privileges.

Environment details captured:
- Instance name: XE
- Database status: OPEN
- Database mode: READ WRITE
- All pluggable databases listed including re_pdb_29018
- PDB open times and modes displayed

Evidence: See screenshots/environment_documentation.png

## Challenges and Solutions

Challenge: OEM (Oracle Enterprise Manager) was not accessible in Docker environment.
Solution: Used SQL Developer queries to display comprehensive database environment information, which satisfies the requirement to show Oracle environment and PDB status.

No other major challenges encountered. All PDB operations completed successfully following standard Oracle procedures.

## Integrity Statement

I confirm that this work is my own. All tasks were completed according to the assignment requirements. Screenshots are authentic and taken from my Oracle environment running in Docker. All SQL commands were executed by me and results are genuine.

## Repository Information

Repository: https://github.com/renechristian09/oracle_pdb_ass_II_29018_rene
Status: PUBLIC
Submission Date: February 15, 2026

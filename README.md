# MariaDB Database Migration – EC2 to Amazon RDS

## Project Overview
This project demonstrates migrating a MariaDB database hosted on an Amazon EC2 instance to Amazon RDS using a logical backup and restore approach.

## Problem Statement
Managing a database directly on an EC2 instance requires manual administration, maintenance and backup management. This project demonstrates migrating the database to Amazon RDS for managed database operations.

## AWS Services & Technologies
- Amazon EC2
- Amazon RDS (MariaDB)
- Amazon Linux 2023
- AWS Security Groups
- SSH
- MariaDB
- mysqldump
- SSL/TLS

## Architecture
Local Machine (Git Bash) → SSH → Amazon EC2 (MariaDB) → Database Backup → Amazon RDS (MariaDB)

## Implementation Steps
1. Launched an Amazon Linux EC2 instance.
2. Connected to EC2 using SSH through Git Bash.
3. Installed MariaDB and created a database named `company_db`.
4. Created `employees` and `departments` tables and inserted sample records.
5. Created a logical database backup using `mysqldump`.
6. Created an Amazon RDS MariaDB instance.
7. Configured Security Groups to allow database access from the authorized EC2 instance.
8. Configured SSL certificate verification for the RDS connection.
9. Restored the database backup into Amazon RDS.
10. Verified migrated records and performed new database write operations.

## Testing & Verification
- Verified database connectivity between EC2 and RDS.
- Checked migrated tables and records.
- Tested secure connectivity using SSL.
- Performed a new database insert operation on RDS.

## Key Learnings
- EC2 database setup and administration fundamentals.
- Logical database backup and restoration.
- Amazon RDS configuration.
- Security Group-based access control.
- Secure database connectivity using SSL/TLS.

## Project Outcome
Successfully migrated a MariaDB database from an EC2-hosted environment to Amazon RDS and verified the migrated data and database operations.

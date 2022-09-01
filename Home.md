# Getting Started
## Instructions to execute the standardize FAERS data and generate safety signals ETL process in Pentaho
### System Prerequisites
* Postgres 9.1+ (create table if not exists)
* [Pentaho Spoon](https://sourceforge.net/projects/pentaho/files/latest/download) (built w/ 8.4 then 9.2)
* [AWS S3 bucket](https://aws.amazon.com/s3/) and credentials

## Reference Data Prerequisites
   - a license for the latest available OHDSI CDMV5 Vocabulary tables from the OHDSI
   - [Athena website](http://www.ohdsi.org/web/athena/)

# 1. Clone in repo
    git clone https://github.com/dbmi-pitt/faersdbstats.git

# 2. Setting up your config file

* Open [stage_0_set_pentaho_vars/example_config.config ](../blob/master/stage_0_set_pentaho_vars/example_config.config )
* Add your values
* Save as faers_config.config in repo's parent directory (your BASE_FILE_DIR config variable's value)

## Overview of sections:
1. LOCAL DATA HANDLING - where your files will be locally 
   - REBUILD_ALL_TIME_DATA_LOCALLY=1 triggers local data (data_from_s3) deletion and redownload in (./s3_data_download.sh)
1. TIMEFRAME - LOAD_ALL_TIME=1 and LOAD_NEW_QUARTER=Q1 and LOAD_NEW_YEAR=2022 are defined here, ie Q1 and YYYY.
1. LOCAL LOG - Give your local log a name in this suggested format LOG-*MONTH*-*YEAR*-load.txt ie LOG-July-2022-load.txt
1. ORANGE BOOK - Orange book data download link location 
   - Navigate to https://www.fda.gov/drugs/drug-approvals-and-databases/orange-book-data-files 
   - Get CEM_ORANGE_BOOK_DOWNLOAD_URL value:
![image](https://user-images.githubusercontent.com/23246691/187484306-1d697569-1996-428d-adf7-f46cceffe979.png)
   - Download the file and set CEM_ORANGE_BOOK_DOWNLOAD_FILENAME to name of file downloaded
![image](https://user-images.githubusercontent.com/23246691/187484433-cd31eadc-bf3c-4792-9482-798095d32f25.png)
1. AWS - s3 bucket information (`$aws configure list` command should return same values)
1. DATABASE - main postgres database config vars
1. PENTAHO LOG DATABASE - name the table that will reside in your main database's public schema
1. COMPARISON DATABASE - if you have an older database to compare against, define it here, otherwise repeat main db's configuration to prevent errors



ie: ${BASE_FILE_DIR} would be the '/path/to/your' of '/path/to/your/repo' (repo's parent directory)

# 3. Open [./meta.kjb](../blob/master/meta.kjb) in pentaho
#### You can right click through the meta.kjb to easily open other stages
![image](https://user-images.githubusercontent.com/23246691/187289816-9e547228-1808-48db-a9d0-677fe1227b7a.png)

# 4. Run stage_#'s in order
  - Follow wiki pages for additional stage documentation

## [Conceptual overview](./FAERS-DB-Stats-Overview)
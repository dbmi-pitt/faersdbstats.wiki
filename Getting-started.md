# Preq's
* Postgres
* Pentaho Spoon (built w/ 8.4 then 9.2)
* Aws s3 bucket and credentials

# 1. Clone in repo
- [ ] Clone in this repository to your local computer /path/to/your/repo/

note: ${BASE_FILE_DIR} would be then '/path/to/your' (repo's parent directory) which should hold your faers_config.config file, which has values you'll need to set-up.

# 2. Setting up your config file

* Open stage_0_set_pentaho/example_config.config 
* Add your values
* Save in repo's parent directory BASE_FILE_DIR

## Overview of sections:
1. LOCAL DATA HANDLING - where your files will be locally
1. LOCAL LOG - Give your local log a name in this suggested format LOG-*MONTH*-*YEAR*-load.txt ie LOG-July-2022-load.txt
1. PENTAHO - path/to/faersdbstats/repo/location
1. AWS - s3 bucket information ('$aws configure list' command should return same values)
1. DATABASE - main postgres database config vars
1. PENTAHO LOG DATABASE - name the table that will reside in your main database's public schema
1. COMPARISON DATABASE - if you have an older database to compare against, define it here, otherwise repeat main db's configuration to prevent errors
1. TIMEFRAME - LOAD_ALL_TIME=1 and LOAD_NEW_QUARTER=Q1 and LOAD_NEW_YEAR=2022 are defined here, ie Q1 and YYYY.


#Orange book data download link location #https://www.fda.gov/drugs/drug-approvals-and-databases/orange-book-data-files #"Orange Book Data Files (compressed)" < path from link w/ text "Orange Book Data Files (compressed)"

CEM_ORANGE_BOOK_DOWNLOAD_FILENAME
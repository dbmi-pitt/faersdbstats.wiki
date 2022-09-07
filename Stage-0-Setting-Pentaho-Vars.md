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


## First define BASE_FILE_DIR as a parameter within the job properties dialog window in the stage_0 job

![image](https://user-images.githubusercontent.com/23246691/188012256-783abadd-47d1-4daa-ae0f-ed78a2ee605a.png)
^change **Default value** from "/path/to/repos/parent/directory" to the directory path

## Run stage_0_set_pentaho_vars.kjb twice by clicking the run button ▶︎ !
![image](https://user-images.githubusercontent.com/23246691/187518833-9339b416-a57c-42c3-b48c-f2e0c2edcc3c.png)
- Note: This must be done after setting up your values in your faers_config.config and placing it in your parent directory:
- It must be successful before you can move on
  - If it fails on first run, so run twice

[Stage 1 Wiki](./Stage-1-Setup-Reference-and-Mapping-Data)
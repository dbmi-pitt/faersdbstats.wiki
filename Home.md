# Getting Started
## Instructions to execute the standardize FAERS data and generate safety signals ETL process in Pentaho
### System Prerequisites
* Postgres 9.1+ (create table if not exists)
* [Pentaho Spoon](https://sourceforge.net/projects/pentaho/files/latest/download) (built w/ 8.4 then 9.2)
* [AWS S3 bucket](https://aws.amazon.com/s3/) and credentials

### Reference Data Prerequisites
   - a license for the latest available OHDSI CDMV5 Vocabulary tables from the OHDSI
   - [Athena website](http://www.ohdsi.org/web/athena/)

# Your machine's file layout:
![image](https://user-images.githubusercontent.com/23246691/188929073-39e865b6-8bbf-44bb-ba99-9e146a4df792.png)

- data_from_s3 (is created by pentaho)

- faersdbstats (is created by cloning in the repo)

- logs (is created by pentaho in stage_1_setup.kjb)

- my_config.conf (you create from the [example_conf.conf](https://github.com/dbmi-pitt/faersdbstats/blob/master/stage_0_set_pentaho_vars/example_config.config)) 

# AWS S3 FAERS ('12 Q4 and newer) file layout
![image](https://user-images.githubusercontent.com/23246691/188898593-f7b47821-833c-4395-913f-c16683ff38f0.png)
# AWS S3 LAERS ('12 Q3 and older) file layout
![image](https://user-images.githubusercontent.com/23246691/188899695-9e06b432-816a-473a-827d-7747e8c3dff9.png)

# Use cases:
## All time 
   - config var
     - LOAD_ALL_TIME=1
       - Drops all tables
     - REBUILD_ALL_TIME_DATA_LOCALLY (1=yes or 0=no)
        - if **yes**... (clobber alert back up your local domain import files)
            - Stage one
                - runs fda data download scripts for laers and faers
                - attempts to rebuild domain import files (stage_1_setup > fix_fda_data step *needs developement*)
                - syncs/uploads to s3 bucket
            - Stage two
                - s3 data sync (should be quick no change)
        - if **no**...
            - Stage one
                - skips downloads
            - Stage two
                - s3 data sync (should be quick no change; or downloads all data if not locally)
   - puts all data faers and laers onto your s3 bucket
   - downloads all s3 data to your machine
   - loads into your local postgres database
## Add one new quarter of data to local database 
   - config vars 
     - LOAD_NEW_YR=2022 
     - LOAD_NEW_QTR=Q4
     - LOAD_ALL_TIME=0
   - downloads new quarter of data locally
   - puts new quarter of data onto s3
   - loads new quarter of data into your postgres database

# 1. Clone in repo
    git clone https://github.com/dbmi-pitt/faersdbstats.git

# 2. Setting up your config file

* Open [stage_0_set_pentaho_vars/example_config.config ](../blob/master/stage_0_set_pentaho_vars/example_config.config )
* Add your values
* Save as faers_config.config in repo's parent directory (your BASE_FILE_DIR config variable's value)

# 3. Open [./meta.kjb](../blob/master/meta.kjb) in pentaho
#### You can right click through the meta.kjb to easily open other stages
![image](https://user-images.githubusercontent.com/23246691/187289816-9e547228-1808-48db-a9d0-677fe1227b7a.png)

# 4. Run stage_#'s in order
  - Follow wiki pages for additional stage documentation

## [Conceptual overview](./FAERS-DB-Stats-Overview)
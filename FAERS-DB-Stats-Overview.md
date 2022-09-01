# Use cases
1. Adding new quarters of data to our faers (and laers) database
2. Reloading all the quarters of data

# [meta.kjb](../blob/pentaho_stages/meta.kjb) is a conceptual overview job
  -meta.kjb is to be opened and viewed in Pentaho
![image](https://user-images.githubusercontent.com/23246691/187960016-6d962140-9779-452d-98eb-c1db04481a4a.png)
note: in jobs (.kjb) arrows/hops transfer data and effectively "order steps" while in transforms they ONLY transfer data

## Guidelines:

- All database connections done at the Pentaho level

- Locally /path/to/downloaded/faersdbstats_repo/ would imply ${BASE_FILE_DIR} will be configured to /path/to/downloaded/

- Downloaded data will go into your local machine's data folder **1 level above** the root level of your repository and then uploaded into the s3 location configured in your .config file. (${BASE_FILE_DIR}/data_from_s3/)

- Data will be stored within statically named folders within the data folder (ie Demographic data within data/demo)
   for example:
```
        ...
        /local/path/to/data_from_s3/laers/demo/2012/Q2
        /local/path/to/data_from_s3/laers/demo/2012/Q3
        /local/path/to/data_from_s3/faers/demo/2012/Q4
        ...
        /local/path/to/data_from_s3/faers/demo/2021/Q4

        /local/path/to/data_from_s3/laers/drug/2012/Q2
        /local/path/to/data_from_s3/laers/drug/2012/Q3
        /local/path/to/data_from_s3/faers/drug/2012/Q4
        ...
        /local/path/to/data_from_s3/faers/drug/2021/Q4
```
- In summary
```
       /local/path/to/  (should equal your BASE_FILE_DIR)
       /local/path/to/faersdbstats (should equal your FAERSDBSTATS_REPO_LOCATION)
       /local/path/to/data_from_s3 (where data going into your db goes; will be 1 quarter OR all data)
```

## faers vs laers (legacy) timeframes
laers switches from 2012 Q3 (laers) to 2012 Q4 (faers); legacy being oldest to '12 Q3

it will loop these domains demo, drug, indi, outc, reac, rpsr, and ther. 

- All quarters or single new quarter will be cat'd into one *_data_to_upload.txt file
  for example
        /local/path/to/data_from_s3/faers/demo/demo.txt

- Data will be staged in one file, then loaded to the domain table in stage_3. 
  - if LOAD_ALL_TIME=1 then
    - data_from_s3/faers/demo/demo.txt to demo table 
  - else LOAD_NEW_YEAR && LOAD_NEW_QUARTER
    - data_from_s3/{year}/{quarter}/DEMO12Q4.txt > data_from_s3/faers/demo/demo.txt > demo table
note: the demo_data_to_upload.txt will not be uploaded to s3, data/demo/{year}/{quarter}/data.txt will be?

[Stage 0 Wiki](./Stage-0-Setting-Pentaho-Vars)

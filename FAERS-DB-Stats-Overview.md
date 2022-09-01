# Use cases
1. Adding new quarters of data to our faers (and laers) database
2. Reloading all the quarters of data

# [meta.kjb](../blob/pentaho_stages/meta.kjb) is a conceptual overview job
  -meta.kjb is to be opened and viewed in Pentaho
![image](https://user-images.githubusercontent.com/23246691/187960016-6d962140-9779-452d-98eb-c1db04481a4a.png)
note: in jobs (.kjb) arrows/hops transfer data and effectively "order steps" while in transforms they ONLY transfer data

## Guidelines:

- All database connections done at the Pentaho level

- Local file layout ought to be:
```
       /local/path/to/faersdbstats (where you cloned this; should equal your FAERSDBSTATS_REPO_LOCATION)
       /local/path/to/  (1 level above repo; should equal your BASE_FILE_DIR)
       /local/path/to/data_from_s3 (where data going into your db goes; will be 1 quarter OR all data)

       $BASE_FILE_DIR must equal /local/path/to
       $FAERSDBSTATS_REPO_LOCATION must equal /local/path/to/faersdbstats
```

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

## FAERS vs LAERS (legacy) timeframes
LAERS switches from 2012 Q3 (LAERS) to 2012 Q4 (FAERS); legacy being oldest to '12 Q3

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

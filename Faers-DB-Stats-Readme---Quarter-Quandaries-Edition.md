The current purpose of this wiki is to provide some direction for 2 primary use cases:
1. Adding new quarters of data to our faers database or 
2. reload all the quarters of data.

Some guidelines:

- All database connections done at the Pentaho level

- Downloaded data will go into your local machine's data folder **1 level above** the root level of your repository and then uploaded into the s3 location configured in your .config file.

- Data will be stored within statically named folders within the data folder (ie Demographic data within data/demo)
   for example:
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
note: faers vs (legacy) laers switches from 2012 Q3 (laers) to 2012 Q4 (faers); legacy being oldest to '12 Q3

it will loop these domains demo, drug, indi, outc, reac, rpsr, and ther. 

- All quarters or single new quarter will be cat'd into one *_data_to_upload.txt file
  for example
        /local/path/to/data_from_s3/faers/demo/demo.txt

- If needed, logic around a single quarter or all data will be defined as a Boolean in the .config or simply an empty vs sql string variable 
(ie use case new quarter data, therefore we don’t want to truncate tables)
(ie 
    union all 
    select * from demo_legacy…
)
(ie drop table string environment variable  ? ) 

- Data will be cat'd into one file, then loaded into a staging table, before being added to main table. (ie loaddata/demo_data_to_upload.txt, to demo_staging table, to demo table)  note: the demo_data_to_upload.txt will not be uploaded to s3, data/demo/{year}/{quarter}/data.txt will be?

**Preferences noted over current version:**

- we get rid of all create_*

- all load_* become a single transform (to allow for parallel processing)

- load new data into “staging” temp data 
- then separate step that moves to demo legacy

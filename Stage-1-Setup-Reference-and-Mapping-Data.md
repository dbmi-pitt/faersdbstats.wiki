This stage brings in the configuration variables set by twice running the stage_0_set_vars.kjb which loads your ${BASE_FILE_DIR}/faers_config.config variables in to JVM of Pentaho, needed for running everything in this repo. (see stage_0)

1. Creates a pdi_logging table in your ${DATABASE_NAME}'s public scheme which will store the data viewable in pentaho's execution results window pane (shown after job's run) especially the data, within execution results > history tab

2. Creates database schemas

3. Uses ${LOAD_ALL_TIME} configuration variable to follow one of 2 paths for steps needed to load all the data, or specific new quarters of data.
   - if LOAD_ALL_TIME=1 (yes) then...
     - all datatables will be dropped
     - country_codes reloaded
   - else 
     - Refresh orange book data...
       - script will download new quarter from ```https://fis.fda.gov/content/Exports/aers_ascii_"${LOAD_NEW_YEAR}${LOAD_NEW_QUARTER,,}```
       - script will upload to s3://your-bucket-location/${CEM_DOWNLOAD_DATA_FOLDER}_setup

1. Country Codes Job
   - Creates country codes by loading from file on s3 and manually inserting 32 country codes

1. Orange book job
   - downloads new orange book data 
   - uploads new orange book data to s3://your-bucket/data_new
   - loads orange book data,  products.txt exclusivity.txt and patent.txt

1. Creates nda table

1. Eu drug name active ingredient job
   - creates table
   - uploads to s3
   - runs eu_drug_name_active_ingredient transform which loads data into db

1. Creates drug usagi mapping table

[ Fresh FDA Data Wrangling ](https://github.com/dbmi-pitt/faersdbstats/blob/master/stage_1_setup/data_from_fda_scripts/readme.md)

[Stage 2 Wiki](./Stage-2-Initial-Data)
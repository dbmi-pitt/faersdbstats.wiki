1. Creates MEDDRA SNOMED mappings
1. Creates domain (demo, drug, outc, reac, rpsr, ther) tables
1. Logs progress in your `${BASE_FILE_DIR}/${LOG_FILENAME} (ie LOG-July-2022-load.txt)`
1. Removes and redownloads data into `${BASE_FILE_DIR}/data_from_s3`
   - see domain import file tweaks and s3_data_download variants
1. Creates Legacy Database Structures (ie demo_legacy for data 

[Stage 3 Wiki)[./Stage-3-LAERS-and-FAERS-Transforms]
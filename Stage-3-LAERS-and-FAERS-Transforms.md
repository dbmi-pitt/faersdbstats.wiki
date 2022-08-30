## Important
### Data is always loaded from the staged `${BASE_FILE_DIR}/"domain"/"domain".txt (ie /repos/parent/dir/demo/demo.txt for demographic data source)
### Parallel processing on transforms means all domains load at ones
### Domain tables are automatically truncated (an impulse start then stop will drop lots of data!!)

## Troubleshooting
### 
#### To focus trouble-shoot one domain disable hops 


and see s3_data_download.sh variants to rebuild staged source file
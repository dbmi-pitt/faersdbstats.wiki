# Important
- Data is always loaded from the staged `${BASE_FILE_DIR}/"domain"/"domain".txt (ie /repos/parent/dir/demo/demo.txt for demographic data source)
- Parallel processing on transforms means all domains load at once
- Domain tables are automatically truncated (an impulse start then stop will drop lots of data!!)

All hops enabled:
![image](https://user-images.githubusercontent.com/23246691/187460211-33f9cdff-ac30-4e1a-8fda-799cde689921.png)

# Troubleshooting
 
- To focus trouble-shoot one domain disable hops
  - example only domain enabled:
    ![image](https://user-images.githubusercontent.com/23246691/187460350-25109473-70fd-4001-8792-608b44abf8a4.png)


and see s3_data_download.sh variants to rebuild staged source file
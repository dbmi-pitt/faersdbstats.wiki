# Important
- Data is always loaded from the staged `${BASE_FILE_DIR}/"domain"/"domain".txt (ie /repos/parent/dir/demo/demo.txt for demographic data source)
- Parallel processing on transforms means all domains load at once
- Domain tables are automatically truncated (an impulse start then stop will drop lots of data!!)

All hops enabled:
![image](https://user-images.githubusercontent.com/23246691/187460211-33f9cdff-ac30-4e1a-8fda-799cde689921.png)

# Troubleshooting
 
- To troubleshoot one domain disable hops
  - example only demo domain enabled:
    ![image](https://user-images.githubusercontent.com/23246691/187460350-25109473-70fd-4001-8792-608b44abf8a4.png)

- To view staged source file
  - cd to `${BASE_FILE_DIR}/"domain"` (ie /repos/parent/dir/demo)
    - run `head demo.txt` `tail demo.txt`
- To edit header (first line) of staged domain.txt
  - open .txt file in vscode (it can hang where libreoffice calc cannot due to size of file)
  - ...or `sed -i '0,/\$yr\$qtr/{s/\$yr\$qtr/\$qtr\$yr/}' indi.txt` [swap first occurrence](https://stackoverflow.com/questions/148451/how-to-use-sed-to-replace-only-the-first-occurrence-in-a-file)
- To create file you can open in libreoffice calc `sed '15001,$ d' domain.txt > domain_with_15001_lines.txt`

and see s3_data_download.sh variants to rebuild staged source file
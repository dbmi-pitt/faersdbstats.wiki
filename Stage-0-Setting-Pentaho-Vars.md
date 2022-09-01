## FIRST define BASE_FILE_DIR as a parameter within the job properties dialog window in the stage_0 job

![image](https://user-images.githubusercontent.com/23246691/188012256-783abadd-47d1-4daa-ae0f-ed78a2ee605a.png)
^change **Default value** from "/path/to/repos/parent/directory" to the directory path

## Run stage_0_set_pentaho_vars.kjb twice by clicking the run button ▶︎ !
![image](https://user-images.githubusercontent.com/23246691/187518833-9339b416-a57c-42c3-b48c-f2e0c2edcc3c.png)
- Note: This must be done after setting up your values in your faers_config.config and placing it in your parent directory:
- It must be successful before you can move on
  - If it fails on first run, so run twice

[Stage 1 Wiki](./Stage-1-Setup-Reference-and-Mapping-Data)
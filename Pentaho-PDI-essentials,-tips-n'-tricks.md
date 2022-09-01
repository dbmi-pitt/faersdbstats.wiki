***
# faersdbstats - stage 0 - setting variables in Pentaho JVM
- When setting vars by running stage_0_set_pentaho_vars.kjb expect errors on first run, simply run again
- If you've closed spoon between jobs you will need to reset variables by re-running stage_0's job.
***
# Database connections
##### Within Pentaho (for stages_1 and higher) you should see your database connections on the left
![image](https://user-images.githubusercontent.com/23246691/187289515-8f383c5e-a97d-4678-ba8a-95ec38c9e2f6.png)
* After running stage_0 w/ a good config file you should be able to double click the db connections and click "test" to test the connection
* Check with Tools > Database > Explore

# Job tips

## Ordering Steps
#### An example of a logic if's in between steps is in the meta.kjb w/ the SUCCESS IF LOAD_ALL_TIME=1 (red hop/arrow taken if fails; green hop taken if true)
![image](https://user-images.githubusercontent.com/23246691/187287820-f236c12e-f57a-43e7-8966-72db40b24da5.png)

***
## Job creation
#### To quickly create a hop, left click on first step then center click first step and then center click on 2nd step.
#### Share your database connection to make them available to new jobs and transforms
![image](https://user-images.githubusercontent.com/23246691/187453233-cbd20f6d-f36e-4907-8f03-02606dc134fe.png)

## To run only one step of a job
Click a green hop arrow to disable it, then click run, and set "Start job at:"
![image](https://user-images.githubusercontent.com/23246691/188000261-c1b1b990-4ac5-424d-adf4-d6157cbed578.png)
^Example of only running stage_5


***
# Transformations
Disabling a hop in a transform effectively disables the connected steps

***

#### Transform steps run in parallel however an example of a flow control blocking step (a "wait") is implemented in stage_4_faers_outc_log_qtrs.kjb

***

Some helpful getting started w/ Pentaho tutorials:
https://www.youtube.com/watch?v=pKn2oWGM3RA&list=PLugvKv0YE9AzPehm2oArspyCRRwQMiN1o




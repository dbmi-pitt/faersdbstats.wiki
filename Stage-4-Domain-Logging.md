#FAERS - Domain Level

# Simply run stage_4_meta.kjb and it will...

## 1. Counts the number of records in Legacy LAERS domain tables (ie demo) and also in your comparison database 

example log of INDI domain's table having same number of rows as comparison's INDI table:
>INDI_LEGACY<br>
>7382451 <-  DATABASE_NAME<br>
>7382451 <-  DATABASE_COMPARISON_NAME<br>
>INDI_LEGACY PERFECTO!!!<br>

example of your database having extra rows of data in the domain table when compared to the database
> DEMO<br>
> 13440024 <-  DATABASE_NAME<br>
> 12061699 <-  DATABASE_COMPARISON_NAME<br>
> 1378325  EXTRA<br>

...if records missing it will indicate "n MISSING"

## 2. Counts the number of records in FAERS domain tables (ie demo) and also in your comparison database

example from log of a match of DRUG domain

> DRUG<br>
> 52584088 <-  DATABASE_NAME<br>
> 52584088 <-  DATABASE_COMPARISON_NAME<br>
> DRUG PERFECTO!!!<br>

## 3. Compares quarters of domain data

Example results:

> RPSR  - 14046 - 21 - 1 - identical<br>
> RPSR  - 13123 - 21 - 2 - identical<br>
> ^matches<br>
> RPS4  - 25933 - 12 - 4 - deleted<br>
> RPSR  - 25933 - 12 - 4 - new<br>
> RPSR  - 16855 - 21 - 3 - deleted<br>
> RPSR  - 4936 - 21 - 4 - deleted<br>
> RPSR  - 13091 - 22 - 1 - deleted<br>
> ^differences<br>





#LAERS - Domain Level 

#Individual Quarters
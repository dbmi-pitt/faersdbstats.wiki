#FAERS - Domain Level

# Simply run stage_4_meta.kjb and it will...

## 1. Counts the number of records in Legacy LAERS domain tables (ie demo) and also in your comparison database 

example log of INDI domain's table having same number of rows as comparison's INDI table:
>INDI_LEGACY<br>
>7382451 <-  cem_pitt_2022<br>
>7382451 <-  cem<br>
>INDI_LEGACY PERFECTO!!!<br>

## 2. Counts the number of records in FAERS domain tables (ie demo) and also in your comparison database

example from log of a match of DRUG domain

> DRUG<br>
> 52584088 <-  cem_pitt_2022<br>
> 52584088 <-  cem<br>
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
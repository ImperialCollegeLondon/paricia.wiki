# Scenarios

To benchmark the performance of the database when the number of measurement models is reduced from around 30 to just 1, several scenarios with synthetic data have been created:

## Scenario 1

This scenario creates synthetic data for a single station and a set of variables (10) for 23 years. It results in a database structure where the number of records is spread evenly across the years and variables. As the default chunk time interval for the TimescaleDB is 1 day, this scenario results in many chunks (>8000) with just a few records each (~3000).

## Scenario 2

This scenario creates synthetic data for a set of stations (23) and variables (10) for a single year. It results in a database structure where the number of records is spread evenly across the years and variables, as before, but compressed in a single day. As the default chunk time interval for the TimescaleDB is 1 day, this scenario results in not that many chunks (365) and a higher number of records per chunk that the previous scenario (~66000), although the total number of records is the same. Even per chunk, the number of records is still pretty small, suggesting that the performance will not be that different.

# Data injection results

The following chart shows the time it takes to create 100k records at a time as a function of the number of records already present for two scenarios. As it can be seen, not only the performance is pretty good but also it is rather independent on the total number of records present or how they are spread over time (it could have been different as the table is internally partitioned in the time dimension). As a reference, the current live system they have has 16.5 million records as described in [this link](https://github.com/ImperialCollegeLondon/paricia/issues/116#issuecomment-1898383763), so we are going a step further with this, although we have no information on data injection times. Injecting data is typically done asynchronously, so performance is less of an issue in this case, anyway.

![MicrosoftTeams-image](https://github.com/ImperialCollegeLondon/paricia/assets/6095790/97e83c40-35f2-4aa8-a3b6-aad081357c46)

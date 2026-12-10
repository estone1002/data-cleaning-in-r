# data-cleaning-in-r
Data cleaning and transformation in R using Common Core data

# Impact of Charter Schools on School Demographics

**Status:** Completed
**Last updated:** 2021-05-01

## Research questions

Have charter schools increased over the last 3 years? Has this changed the demographic composition of all public schools?

How does the number of students eligible for free and reduced-price lunch differ between public and charter schools?

Key variables: school name, student count, year, total students on free or reduced lunch

## Data

| Source | File | Use | Years |
|---|---|---|
| Common Core of Data | Lunch Program Eligibility File | Main variables and covariates | 2016-2018
| Common Core of Data | Membership File | Main variables and covariates | 2016-2018

## Analytic Plan

- Read in csv and conduct summary statistics on key variables
- Subset data to remove extraneous variables
- Clean data (changing variable names, recoding variables, using loops to address missing data)
- Create new variables (row totals, identify charter schools via substring)
- Merge data and stack by year
- Reshape from long to wide table
- Generate data vis and descriptive statistics

## Results

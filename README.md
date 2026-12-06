# IDS_project - E4
Dataset from: https://andmed.eesti.ee/datasets/toimunud-soidueksamid-eestis?search=s%C3%B5idueksam&type=ALL&sort=createdAt&sortOrder=DESC

#### Project Name: Practical driving test results in Estonia

#### Group : E4

#### Project authors: Jan-Erik Kärner, Silver Nõgols, Kaur Jürgenson.

### File meaning:
1) Raw_data - original dataset from the database
2) MKM50_lisa18 - Annex 18 to the Regulation of the Minister of Economic Affairs and Communications No. 50 of 21 June 2011 “Procedure for the Examination of Motor Vehicle Drivers,Granting of Driving Rights, and Forms of Driving Licences, as well as Requirements for Examination Vehicles. In short, what special conditions mean.
3) Cleaned_data - cleaned version of the original data for the prediction model
4) E4_Driving_school.ipynb - file where data is cleaned and used to predict the best driving school, what influenced the test result


### How to replicate Driving School Rankings:

To reproduce the exact same rankings, tables, and figures on another computer, follow these steps:

1) Obtain the source dataset:

Download the Estonian Transport Administration's (Transpordiamet) public practical driving exam dataset. We used exam results from 2021 to 2025.

Only nine columns are needed: KATEGOORIA (license category), SEISUND (exam outcome), VIIMANE_AUTOKOOL (last driving school), ERITINGIMUSED (special conditions), BYROO (exam city/office), EKSAMINEERIJA (examiner), EKSAMI_SOORITAJA (candidate), KUUPAEV (exam date), and SOIDUOPETAJA_KAASAS (instructor present).

2) Apply the exact cleaning rules:

  Filter the dataset to completed exams (SOORITATUD for passed and MITTE_SOORITATUD for failed) that have a known driving school, excluding no-shows and weather/technical cancellations.

  Reclassify B96 trailer exams (rows where ERITINGIMUSED contains '96') separately from standard Category B so trailer exams do not skew passenger-car statistics, and exclude categories with fewer than two driving schools.

  Create the exam-level covariates: each student's attempt number within that category (capped at 4+), automatic gearbox indicator (code '78'), instructor presence indicator ('J'), and driving school–category pairs.

3) Run the models and export the outputs:

  Fit the L2-penalized logistic regression (C = 0.5, lbfgs solver) with 10.0 scaling on broad fixed variables (category, city, attempt number, gearbox, instructor) and 1.0 scaling on individual driving schools and examiners to shrink noisy small-sample estimates toward the average.

4) Compute the adjusted driving school leaderboard across all categories using the 95% confidence interval lower bound.

    Filter strictly to standard Category B to run the leave-one-out factor weight evaluation and the controlled seasonal and monthly regressions, generating the two final comparison charts. Because the pipeline uses no random data splitting and relies on fixed solver settings, running it on the same input file will always produce identical numbers and graphs.

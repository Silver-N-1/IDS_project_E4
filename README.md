# IDS_project - E4
Dataset from: https://andmed.eesti.ee/datasets/toimunud-soidueksamid-eestis?search=s%C3%B5idueksam&type=ALL&sort=createdAt&sortOrder=DESC

#### Project Name: Practical driving test results in Estonia

#### Group : E4

#### Project authors: Jan-Erik Kärner, Silver Nõgols, Kaur Jürgenson.

### File and folder meaning:
1) Raw_data - original dataset from the database
2) Extras - contains official reference documentation and legal annexes from the  Estonian Transport Administration and Riigi Teataja that explain how to read, decode, and interpret the raw driving exam CSV files
3) README-se-AA(1).md: The official dataset guide (in Estonian and English) defining every CSV column along with instructions for properly importing the UTF-8 CSV files.
4) MKM50_lisa18.pdf: (Annex 18 to Regulation No. 50): The official lookup table for the numeric codes in the ERITINGIMUSED column.
5) MKM_28092020_m59lisa3.pdf: (Annex 3 to Regulation No. 50): The legal specifications, diagrams, and grading rules for Stage 1 mandatory maneuvering exercises. Including time limits and exercise-level failure criteria.
6) m50_lisa4.pdf: (Annex 4 to Regulation No. 50): The legal checklist of Stage 2 on-road driving skills and traffic behavior competencies evaluated during the test, along with the three-tier grading scale.
7) Cleaned_data - cleaned version of the original data for the prediction model
8) E4_Driving_school.ipynb - file where data is cleaned and used to predict the best driving school, what influenced the test result
9) E4_Failures_and_Examiners.ipynb - file that analyses Category B failure reasons, shows which errors are unusually common at which driving schools, and compares examiners' pass rates within cities, including the effect of car type and retakes
10) E4_examiner_bureau_mistakes.ipynb - file where examiner, bureau and mistake based patterns are analyzed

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

### How to replicate the analysis of driving school failure reasons and examiner effects on pass rates:

1) Obtain the source dataset:

Use the cleaned file Cleaned_data/yEvery_cleaned.csv, built from the Estonian Transport Administration's (Transpordiamet) public practical driving exam dataset.
Only ten columns are needed: KATEGOORIA (license category), SEISUND (exam outcome), VIIMANE_AUTOKOOL (last driving school), ERITINGIMUSED (special conditions), BYROO (exam city/office), EKSAMINEERIJA (examiner), EKSAMI_SOORITAJA (candidate), KUUPAEV (exam date), MITTEARVESTATUD (not counted) and VEAD (faults).

2) Apply the exact cleaning rules:

Filter the dataset to standard Category B exams that have a known outcome and a known driving school (failure analysis) or a known examiner and office (examiner analyses).
Exclude B96 trailer exams (rows where ERITINGIMUSED contains '96') so trailer exams do not skew passenger-car statistics.
Create the exam-level variables: a passed indicator (SOORITATUD = 1, MITTE_SOORITATUD = 0), the list of individual errors per failed exam (MITTEARVESTATUD and VEAD joined and split at '|', each error counted once per exam), an automatic gearbox indicator (code '78' or the word AUTOMAAT), and each candidate's attempt number (exams sorted by date and numbered per candidate; anything after the first is a retake).

3) Compute the failure reason and driving school error tables:

Count how many failed exams contain each error and divide by the number of failed exams and by the number of all exams to get the 15 most common errors nationwide.
For driving schools with at least 100 exams, divide each school's error count by its total exams to get the school's error rate, and compare it with the national rate (nationwide error count divided by all exams) for errors that occur at least 300 times nationwide.
Measure each difference as excess in percentage points (school rate minus national rate) and as relative risk (school rate divided by national rate).
Rank the schools in two ways: by the highest relative risk per school (at least 10 occurrences), and by percentage-point excess among pairs with a relative risk of at least 2. Plot the top 15 of each as two side-by-side bar charts.

4) Compute the examiner tables and charts:

Calculate each examiner's pass rate within each city, keeping only examiner–city pairs with at least 100 exams, and subtract the city's overall pass rate to find the strictest and most lenient examiners.
For cities with at least three qualifying examiners, calculate the spread (highest minus lowest examiner pass rate) and standard deviation, and plot the lowest examiner, highest examiner and weighted city average for each city. The chart is saved as examiner_pass_rates_by_city.svg.
Calculate pass rates for manual versus automatic exams and for first attempts versus retakes, then repeat the city spread calculation using only manual first-attempt exams (at least 50 exams per examiner, at least three examiners per city) to check whether examiner differences remain once car type and retakes are removed. Because the pipeline uses no random data splitting or model fitting, running it on the same input file will always produce identical numbers and graphs.

### How to replicate examiner, bureau and mistake based pattern results (only for category B):

1) Prepare the input file and environment:

Saves the cleaned exam table as yEvery_cleaned.csv, the file that came from the code above. Besides the nine columns listed above, this analysis also needs MITTEARVESTATUD (skills marked as not passed) and VEAD (recorded errors). Both contain one or more Estonian codes separated by "|". Both of those columns will be described in this readme chapter as "mistakes" from now on, although on all graphs they are shown separately.

2) Standardise bureau names and load the data:

Merges every bureau name containing "tallinn" into a single "Tallinn" and overwrites yEvery_cleaned.csv, which is safe to re-run. Then loads the file, keeping only Category B exams and translating the Estonian mistake codes into English labels using manually written dictionaries. It also adds a month column and marks an exam as passed (1) only when SEISUND is SOORITATUD. Every other row counts as 0 (there are only two unique rows in the clean file).

3) Detect examiners who move between bureaus and plot bureau pass rates:

An examiner counts as working in several bureaus if they have at least 20 exams in each of at least 2 bureaus. A month is "active" in a bureau when the examiner gave at least 3 exams there. Gaps of up to 10 empty months do not end a work period, and periods shorter than 8 months are ignored. The start and end of each remaining period are recorded as "arrived" and "left" events, except when they fall within 10 months of the start or end of the dataset.

Pass rates are 3-month centred rolling averages, drawn only for bureaus with at least 100 exams and for windows with at least 40 exams. This step saves eksamineerijate_liikumised.csv (the events table) in the working folder.

4) Rank examiner strictness and compare mistake patterns:

Each multi-bureau examiner is compared with all other examiners in the same bureau in the same month, using only months with at least 5 other exams. The result is an expected pass rate, the difference in percentage points and a binomial z-score. Examiners with at least 100 exams and at least one move event are ranked, and the 3 strictest and 3 most lenient are carried into the charts.

The charts show their bureau's pass rate with and without them, and a heatmap of the 8 mistakes whose frequency differs most between their bureaus (a mistake needs at least 5 occurrences). A bureau-level heatmap shows the 12 most common mistakes against the national rate (nothing to do with examiners). Each mistake is counted once per exam.

5) Generate the seasonal mistake charts:

The 8 most frequent mistakes by calendar month, nationally and per bureau, for both mistake columns.

6) Generate the bureau mistake charts:

This was done as a three step process with useful results coming only from the third step.
Step 1:
Find the 15 bureau–mistake pairs most over-represented compared with the national average (bureau % divided by national %), requiring at least 10 occurrences and at least 0.1% nationally. 
Step 2:
Take the same bars, with a dot for each examiner who has at least 50 exams in that bureau. The labels "Ex k/m" and "Sch k/m" show how many of the qualifying examiners and driving schools (at least 50 exams in the bureau) are above the national average.
Step 3:
Keep only pairs where at least 60% of examiners (and at least 2 examiners) are above the national average. Pairs are ranked by examiner share, then median examiner ratio, then bureau ratio.

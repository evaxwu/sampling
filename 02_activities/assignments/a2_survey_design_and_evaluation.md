# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used

# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `3`

Describe the purpose of your survey:
```
The purpose of my survey is to examine the relationship between age and musical taste, specifically perceptions of popular music. I aim to investigate this relationship from both cross-sectional (between-subjects) and retrospective longitudinal (within-subjects) perspectives. Longitudinally, I hope to examine whether individuals' musical tastes change as they grow older. Cross-sectionally, I aim to investigate whether this relationship differs across generations, by comparing the musical tastes of individuals from different age groups.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
- Target population: individuals of all ages who listen to popular music
- Sampling frame: a list or accessible pool of individuals from which participants can be recruited, such as UofT students, facult, and staff, community organizations, online survey panels, or social media platforms
- Sampling units: the individual people selected or recruited from the sampling frame to participate in the survey
- Observational units: each individual's reported musical taste at different ages (nested within each sampling unit)
```

Your 5-10 question survey:
```
1. What is your favourite song at the moment?

2. How old are you? (Please enter your age in years.)

3. What was your favourite song during elementary school (approximately ages 6–11)?

4. What was your favourite song during middle school (approximately ages 12–14)?

5. What was your favourite song during high school (approximately ages 15–18)?

6. What was your favourite song after high school (if applicable)?

For the following questions, please indicate how much you agree or disagree with each statement, using a 5-point scale (1 = Strongly disagree, 5 = Strongly agree).

7. Popular music today is better than popular music when I was younger.

8. I find it easier to relate to popular music from my youth than to popular music today.

9. My appreciation of popular music has changed as I have grown older.

10. My musical preferences have become more diverse as I have grown older.
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: cross-sectional, stratified, two-stage probability sampling. The population was first divided into 27 strata based on province and Census Metropolitan Areas (CMAs). Groups of telephone numbers associated with households were selected. One eligible individual aged 15 or older was randomly selected from each sampled household. Rejective sampling was used (a sub-sampling procedure where volunteers and a randomly selected half of non-volunteers did a long interview, while the other half of non-volunteers did a short interview).

2. Sample size: 16760 (~41.9% of 40,000 invitations); Initial field sample = 50,000 units; Invitations to complete electronic questionnaire = 40,000 households; Expected completed questionnaires = 24,000

3. Target population: all persons 15 years of age and older living in private households in the ten provinces of Canada, excluding residents of Yukon, Northwest Territories and Nunavut and full-time (residing for more than six months) residents of institutions.

4. Sampling frame: landline and cellular telephone numbers from the Census and various administrative sources with Statistics Canada's dwelling frame

5. Survey mode(s): electronic questionnaire or through CATI (computer assisted telephone interviewing)

6. Timeline: September to December 2018; reference period was the 12 months preceding the interview date

7. Response rate: 41.9%

8. Weights: recorded in the WGHT_PER variable; adjustments: initial sampling weights, rejective sampling adjustment, non-response adjustment, income calibration, demographic adjustment; bootstrap weights for design-based variance estimation

9. Data processing: used Social Survey Processing Environment (SSPE). Family edits: family relationships were checked to ensure the integrity of matrix data. Consistency edits: e.g., check the respondent age against the respondent birth date. Flow edits: to ensure respondents followed the correct path and fix off-path situations. Error detection was done through edits programmed into the CATI system. The CATI data capture program allowed a valid range of codes for each question and built-in edits, and automatically follows the flow of the questionnaire. All survey records were subjected to computer edits throughout the course of the interview. The CATI system principally edited the flow of the questionnaire and identified out of range values. As a result, such problems were immediately resolved with the respondent. If the interviewer was unable to correctly resolve the detected errors, the interviewer bypassed the edit and forwarded the data to head office for resolution. All interviewer comments were reviewed and taken into account by head office editing. Head office performed the same checks as the CATI system as well as the more detailed edits discussed previously.

10. Cleaning, imputation, etc: A record with missing information was identified as a recipient record. The recipient was compared with other complete records, known as donor records, based on selected characteristics. Donor records are rank ordered with a scoring system and data from the most similar donor was used to fill in the missing values. If multiple donors received the same highest score, one was randomly selected. When donor imputation was not possible, mean imputation among a pool of donors was used. Imputation was conducted in nine stages, covering personal and family income, formal volunteering, informal volunteering, donations, and solicitation methods. Income information was obtained from linking tax records. Respondents were informed about this linkage and could object to it. In particular, personal income information was obtained from 2017 T1FF records for 81.9% of respondents. Family income information was obtained for 81.7% of households. Missing income information for the remaining respondents was imputed.

11. Sources of error: 

- Sampling error, because the survey only collected information from a sample of the target population, estimates may differ from the values that would have been obtained if every eligible person had participated. Statistics Canada used bootstrap methods to estimate sampling variability.
- Coverage error: households without telephones, as well as households with telephone services not covered by the current frame
- Non-response error: Some selected households or individuals did not participate, though survey estimates will be adjusted (i.e. weighted) to account for non-response cases
- Response errors: Respondents may misunderstand questions, misremember activities, or provide inaccurate answers. Statistics Canada used automated checks and manual editing to minimize these errors
- Processing errors: Errors may occur during data entry, editing, coding, or other data-processing procedures

12. Limitations, known biases, etc: 

- Selection & coverage biases: households without telephones, as well as households with telephone services not covered by the current frame, represent a part of the target population that was excluded from the surveyed population; unequal probabilities of selection of respondents, significant differences in sampling fractions between strata (some areas were over-represented in the sample relative to their populations while some other areas were relatively underrepresented)

- Non-response bias: rejection rates varied significantly by province and by respondent type (i.e. a respondent who volunteered versus someone who didn't volunteer), non-response rates may vary by demographic group 

- Self-report bias: The survey relied on respondents reporting their own behaviours. Some individuals may overreport socially desirable behaviours, such as charitable donations or volunteering, because they want to present themselves favourably. Participants' answers might also not reflect the truth because they could not accurately recall their actual experiences within the past 12 months.

13. Links to documentation and any additional sources used: https://www23.statcan.gc.ca/imdb/p2sv.pl?Function=getSurvey&Id=796234&utm_source=chatgpt.com & https://odesi.ca/en/details?id=/odesi/doi__10-5683_SP3_U1AYY0.xml & https://www150.statcan.gc.ca/n1/en/catalogue/45250011
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 13 January 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.

# Mini-Project 2

*Due Friday 11/8 at 9pm.*

## Basic outline

Your project will **wrangle** the Current Population Survey (CPS) datasets in order to reveal **two findings** about topics including but not limited to disability, labor force status, and income. You need to **join at least two datasets**, **tidy data**, **subset, aggregate, and summarize data as necessary**, **create at least one graph**, and **write one function**. You and your partner will then write up your findings in a short data-driven article of **no more than 700 words**. Your deliverable will be written in Quarto.

## Background reading

The unemployment rate of disabled people is higher than their nondisabled counterparts. However, a single measurement of unemployment rate may have limitations (Brucker et al., 2018; Sylla, 2013). One limitation is that it excludes persons not in the labor force who are interested in work (Sylla, 2013). A 2015 survey showed that disabled people are interested in and actively looking for jobs (Kessler Foundation, 2015). Thus, high levels of unemployment rate for disabled population may send the wrong signal to policymakers about the inactivity and interests of them (Brucker et al., 2018). The other limitation is that it may disguise high levels of poverty (Brucker et al., 2018; Sylla, 2013). Some people who are in the labor force do not have a significantly different situation from those who are unemployed in terms of actual activity and income (Sylla, 2013). On the other hand, due to health issues, people may participate in income maintenance programs, such as Social Security Disability Insurance and Supplemental Security Income (Brucker et al., 2015). 

This project is trying to provide a broader range of measurements to look at disability, labor force status, and income, etc. as well as the intersection of disability, gender, race, and other demographic characteristics. Read **Linking public housing employment and disability benefits for working age people with disabilities** (access Perusall via our course Moodle page) to learn how the Current Population Survey (CPS) data can be used to study employment, disability benefits, disability type and provide relevant policy implications. This paper has a focus on public housing and disability benefits. <strong>You can explore other aspects of disability and/or employment. Please be creative in generating your research questions and creating your story!</strong>

## Datasets

The [CPS](https://www.census.gov/programs-surveys/cps.html) is the source of the official Government statistics on employment and unemployment. The CPS has been conducted monthly for over 50 years. Currently, about 54,000 households are interviewed monthly, scientifically selected on the basis of area of residence to represent the nation as a whole, individual states, and other specified areas. Each household is interviewed once a month for four consecutive months one year, and again for the corresponding time period a year later. The [CPS-Annual Social and Economic (ASEC) Supplement data](https://www.census.gov/data/datasets/time-series/demo/cps/cps-asec.html) provides the usual monthly labor force data. The ASEC includes a household record, a family record, and a person record. You can review [the original codebook](codebook/cpsmar22.pdf) to understand the context of the ASEC.

I have constructed the house, family, and person datasets from the 2022 CPS-ASEC data. To help you make sense of these datasets, I will note that the unit of observation in the house dataset is a household, that in the family dataset is a family, that in the person dataset is a person. The relationship among the three datasets is illustrated below:

Household Record<br />
&nbsp;&nbsp;&nbsp;&nbsp;Family Record<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Person 1 (Householder) Record<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Person 2 (Spouse) Record<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Person n (Family Member)<br />

You need to use at least **two** of the three datasets. Before producing your analysis, you will study the [**CPS_OUR_DATASET_CODEBOOK**](codebook/CPS_OUR_DATASET_CODEBOOK.pdf) to select variables for your analysis and learn how to **join these datasets**. 

## Getting started

1. In RStudio, File > New Project > Version Control > Git and then copy and paste the "Clone" URL from your group's repo. Open `MP2.qmd` in RStudio.

## Suggestions

* Start off simple, producing an analysis that just touches the surface of the question. You can layer in more complicated analysis as you go along. Remember minimally viable product!

## Submitting the assignment

1. When you are done, render the document to an `.html` file, commit changes, and then push both the `.qmd` file and the `.html` file to GitHub. That's it for submission. You don't need to submit anything on Moodle.
2. Both group members: Fill out the peer evaluation [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSc0AzdH3ZxZ_xe_FtpPW4iCej9rTEoD9T36IjuLLXbVn19a0w/viewform?usp=sf_link).

## Assessment

You will be evaluated on the extent to which your mini-project demonstrates fluency in the following standards (the number in () indicates the maximum points you can earn for a paticulrar standard for this mini-project):

TRANSFORMING DATA (3)

* Have you used the `select()` or `filter()` function to effectively subset the data?
* Have you used the `group_by()` function in combination with other data wrangling verbs to effectively aggregate the data?

JOINING DATASETS (3)

* Have you effectively joined at least two data frames?

TIDYING DATA (3)

* Have you effectively transformed datasets into new formats (longer or wider) in order to prepare them for further analysis or visualization?

PROGRAMMING IN R (3)

* Have you effectively written a function?

GITHUB (1)

* Have you successfully followed the workflow, including cloning repositories, committing, pulling, pushing, and created branches if needed?

AUTHORING MARKDOWN DOCUMENTS (1)

* Have you successfully formatted the report in Quarto as we discuss in class?
* Have you successfully authored the report in Quarto so that the final submission is production-quality, replete with data tables and/or graphics, and correct spelling and grammar?
* Have you explicitly stated your research question motivating your analysis?
* Does written text make a logical argument supported by your data analysis and communicate your findings effectively?
* Are all accompanying write-ups are coherent and respect the word count limit?
* Have you included citations as footnotes?
* Have you cited AI-generated content if you get help with your programming tasks?

CODE STYLING (1)

* Have you used descriptive variable names?
* Is your code clean, commented, and well-indented?

DATA ETHICS (1)

* Have you included at least one ethical concern in your summary?
* Have you included what you have learned from the assigned disability inclusion readings in your report and at least one policy implication for disabled people from the results of your data analysis?

VISUALIZATION AESTHETICS (1.5)

* Do you use visual cues effectively on the plots?
* Are the values on your plots legible and clear?
* Are all visualizations mindful of the [data-ink ratio](https://sudharsanasai.medium.com/declutter-your-chart-with-data-ink-ratio-6f6908727842)?

VISUALIZATION CONTEXT (1.5)

* Do all visualizations have appropriately labeled axes, legends, titles, etc.? 
* Do your labels and titles accurately identify each row your data presents, variables, filters, geographic context, and temporal context?
* Are your axes set to an appropriate scale?

COMPOSING & INTERPRETING PLOTS (1.5)

* Have you selected appropriate plots based on the variable types presented in the dataset?
* Have you interpreted the data visualizations?
* Does your interpretation detail each row your data presents?
* Does your interpretation detail how the values in the variables you selected were measured?

## Disclaimer
The datasets used in this project are subsets of the CPS-ASEC data and **unweighted**. The results of your analyses **cannot** be generalized beyond the samples collected in these datasets.

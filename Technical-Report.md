Welcome to the info201-Final-Project wiki!

The information below details the technical information of our project.

# *Analysis of the Factors that Affect Sleep*
## Code Name: Sleep201
## Team Members
>Tianhao Yao, John Rosen, Greyson Fields

## Affiliation
- Info-201: Technical Foundations of Informatics
- The Information School
- University of Washington
- Autumn 2019

# 1.0 Introduction
### Problem Situation:
In the States, many people prioritize work and school over sleep, and American labor laws generally encourage this unhealthy behavior. Identifying the factors that affect sleep quality could help policymakers create labor laws that encourage high quality of sleep, which could massively improve general quality of life.
If labor laws were tightened to encourage shorter hours, many companies would suffer as a result. Some countries also have a culture of excessively long workdays. There might be some tension between these cultures and data that doesn’t support long workdays.


### What is the problem?
Personally, I do not get enough sleep. Many people have the same issue. Not receiving an adequate amount of sleep adversely affects health and general well-being in both the short term and the long term. The fact that many people have reduced quality of life because of their sleeping habits is a problem. We aim to identify factors that lead to good sleep duration and quality.

### Why does it matter?
It is a scientifically proven fact that humans need an adequate amount of sleep to maintain a healthy lifestyle.  As said by the National Heart, Lung, and Blood Institute, “sleep plays a vital role in good health and well-being throughout your life" [1]. Getting enough quality sleep at the right times can help protect your mental health, physical health, quality of life, and safety.” Sleep is a pivotal aspect of maintaining a healthy lifestyle both now and in the future.

### How will it be addressed?
Based on the data sets that we are using, we will figure out factors that affect sleep quality and length. The two factors that might affect sleep quality that we are primarily looking at are physical activity and time that people go to sleep. By visualizing these factors in the form of interactive scatter plots, we hope that people viewing our final project can make better decisions about things that they do that might affect their quality of sleep that they might not have known about. 

# 2.0 Research Questions
1. How does physical activity affect sleep?
2. How does overall health (BMI and age) affect sleep?

# 3.0 Data Sets
https://sleepdata.org/datasets/hchs

1046 attributes, 16000 observations

Description:
We ended up resorting to one data set that we found to be the most similar to our research questions that we wanted to answer. We accessed this data from the National Sleep Research Resource, though the data was collected and sponsored by 7 different health organizations. The National Heart, Lung, and Blood Institute was the only sponsor explicitly specified. Our data set has over 1000 variables, however we only plan on using a fraction of these. This data set was initially created out of health surveys given to Hispanic/Latino communities in order to gain a better understanding of health risks specific to these communities. We kept in mind who the indirect stakeholders would be in our analysis, as well as what values may come into play. Because these surveys were performed on such a specific community, we tried to recognize these values as we formed our research question.


# 4.0 Info Visualizations
We have implemented two visualizations. The first visualization we implemented was a scatterplot with interactive axes. One axis has variables that are related to sleep quality, the other axis has variables that are related to physical activity. The second visualization we implemented is a histogram that shows average sleep duration. The set used in the histogram is affected by sliders that contain BMI and age, two factors that we determined to be general indicators of overall health.

# 5.0 Technical Description of Shiny Application
We loaded our data from several .csv files, which are located in /data. We used ggplot, dplyr, and shiny. Our analysis programs are located in / source. The questions our project seeks to answer is 1. How does physical activity affect sleep?
and 2. How does overall health (BMI and age) affect sleep?

# 6.0 Conclusion
Our initial question was "What factors affect sleep quality and duration?" This question was too broad in scope. The data set that we are using has over a thousand variables, many of which describe highly specific health situations and are not broadly applicable to most people. We narrowed these factors down to "general health" and "physical activity." What we gathered from our data visualizations is that physical activity slightly improves sleep quality and duration on average and that general indicators of overall health, specifically BMI and age, generally don't affect sleep duration very much.

# 7.0 References
Sleep Data:
Dean DA 2nd, Goldberger AL, Mueller R, Kim M, Rueschman M, Mobley D, Sahoo SS, Jayapandian CP, Cui L, Morrical MG, Surovec S, Zhang GQ, Redline S. Scaling Up Scientific Discovery in Sleep Medicine: The National Sleep Research Resource. Sleep. 2016 May 1;39(5):1151-64. doi: 10.5665/sleep.5774. Review. PubMed PMID: 27070134; PubMed Central PMCID: PMC4835314.
Zhang GQ, Cui L, Mueller R, Tao S, Kim M, Rueschman M, Mariani S, Mobley D, Redline S. The National Sleep Research Resource: towards a sleep data commons. J Am Med Inform Assoc. 2018 May 31. doi: 10.1093/jamia/ocy064. [Epub ahead of print] PubMed PMID: 29860441.

Redline S, Sotres-Alvarez D, Loredo J, Hall M, Patel SR, Ramos A, Shah N, Ries A, Arens R, Barnhart J, Youngblood M, Zee P, Daviglus ML. Sleep-disordered breathing in Hispanic/Latino individuals of diverse backgrounds. The Hispanic Community Health Study/Study of Latinos. Am J Respir Crit Care Med. 2014 Feb 1;189(3):335-44. doi: 10.1164/rccm.201309-1735OC. PubMed PMID: 24392863; PubMed Central PMCID: PMC3977733.

Patel SR, Weng J, Rueschman M, Dudley KA, Loredo JS, Mossavar-Rahmani Y, Ramirez M, Ramos AR, Reid K, Seiger AN, Sotres-Alvarez D, Zee PC, Wang R. Reproducibility of a Standardized Actigraphy Scoring Algorithm for Sleep in a US Hispanic/Latino Population. Sleep. 2015 Sep 1;38(9):1497-503. doi: 10.5665/sleep.4998. PubMed PMID: 25845697; PubMed Central PMCID: PMC4531418.

# Appendix 1: Data Dictionary

[Link to all variables from the data set](https://github.com/hyperion32/info201-Final-Project/blob/master/data/hchs/datasets/hchs-data-dictionary-0.5.0-variables.csv)

Our data set had over 1,000 variables. We chose to only use a select few for our analysis of physical activity and overall health affecting sleep. Here is a list of the variables that we chose to use in our project:

| Variable Name | Description | Data Type | Measurement Type |
|---------------|-------------|-----------|------------------|
PID             |Subject in the study ID| integer| nominal|
GPAQ_LEVEL      |Level of physical activity (low, med, high)| character| ordinal|
GPAQ_MV_WEEK    |Total physical activity (min/week)| integer| ratio|
GPAQ_TOTAL      |Total physical activity (min/day)| integer| ratio|
GPAQ_WORK       |Work related physical activity (min/day)| integer| ratio|
SAWA101         |Average sleep time in main sleep over weekdays| double| ratio|
SAWA107         |Average sleep efficiency in main sleep over weekdays| double| ratio|
SAWA50          |Average in-bed duration from main sleep period over all days| double| ratio|

# Appendix 2: Reflections

John: So far the project has been difficult to split up evenly between 3 people. Both Tianhao and Greyson have been very good teammates so far. I would say that my r skill is pretty poor and that I need to learn more about working collaboratively on github. Hopefully my skills with shiny will have improved by the time the next deliverable is due. I do not know what the rubric means by "positioning my development as a coder, thinker, innovator," so it is impossible to say how much working on this project has done on that front. In the future, I'll try to take a larger percentage of work in this project, because I feel like I didn't do quite as much as my other two teammates for P2.

Greyson: So far I’ve really enjoyed this project. Although, it did take us a while to figure out what problem we wanted to investigate. Once we figured out what problem we wanted to tackle, it was easy for us to continue on with the project. We were able to gain access to a very high quality data set that took the place of other data sets that we had access to. I found it frustrating trying to get the shiny application to work properly. I feel like there was a lot more background to shiny that would’ve been helpful to have been taught during class. In the future, I will be sure to plan the outline of the project better. I feel as if my team has worked very well together, but we have overcome the large blockers we’ve experienced. The collaboration aspect of this project, diving into shiny and R, and project management of this project has allowed me to grow as an individual. I look forward to the final project fair!

Harry: The project has been helping me to become a better coder and a team member. In this part of the project, I have contributed to the visualization for our shiny application. In the beginning, I was struggling to figure out how can I implement the knowledge that I learned from the book and the lecture to this specific topic. A lot of the sources that I have looked into was not directly helping me to write the code for creating an interactive visualization. However, I have worked on bringing different pieces of information to structure for our specific needs. Besides coding skills, I have tried to contribute to this team project when we are working together. Since I am not the best coder in the team and I was a little behind, the rest of the team members really supported me to perform at my best. 

Project Fair Update: The project fair was very successful. Our team showcased our project to all other students in INFO 201. Multiple TA's as well as the professor, David Hendry, congratulated us on the outstanding work that we did in this project.

# Appendix 3: Use of Envisioning Cards
We used Envisioning Cards to help us define our goals of the project. Specifically, we used the Value Tensions card to reflect on the questions that we wanted to answer and the data that we wanted to analyze. This card involves the process of analyzing what values specific populations may be more responsive to. Other than this card, we used the Changing Hands and Indirect Stakeholder cards.


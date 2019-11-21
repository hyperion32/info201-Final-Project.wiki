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
Based on the data sets that we are using, we will figure out factors that affect sleep quality and length. The two factors that might affect sleep quality that we are primarily looking at are physical activity and time that people go to sleep. By visualizing these factors, we hope that people viewing our final project can make better decisions about things that they do that might affect their quality of sleep that they might not have known about.

# 2.0 Research Questions
- What variables affect sleep quality and duration the most?
- How do socioeconomic factors affect sleep quality and duration?

# 3.0 Possible Data Sets
https://sleepdata.org/data/requests/hchs/start
“Fitness Data Trends”
1046 attributes, 16000 observations
Description:
We ended up resorting to one dataset that we found to be the most relatable to our research questions that we wanted to answer. The data was created by the National Sleep Research Resource. The data was created to analyze the factors of sleep in US Hispanic populations. We accessed the data through the NSRR website, after submitting a proposal of why we needed the data, what we would be using the data for, and who the data would be available to -- and then was approved. Our data set has over 1,500 variables of which we selected specific variables to be included in our analysis. The data set is sampled from the US Hispanic population, which is a small percentage of the population in the United States. This may cause some bias in the data, but nothing material enough to invalidate our research. We kept in mind who the indirect stakeholders would be in our analysis, as well as what values may come into play. Hispanic culture has different values than what our team is familiar with, and we wanted to ensure that we recognize these values.


# 4.0 Info Visualizations
The visualizations we intend to use will enhance the user's experience when navigating our final site. Our visualizations intend to provide an interactive experience, customizable to what type of information the user wants to see.


![First info viz picture](http://thewhyaxis.info/content/45-life-expectancy/expectancy-in1.jpg)
A scatterplot where you can choose the variables on the axes. The X axis only contains continuous sleep-related variables (eg hours of sleep), the Y axis contains other variables (eg weight, hrs of physical activity, food). Prints r value. (*Source*: The Why Axis) [2]

![Second info viz picture](https://www.qualtrics.com/support/wp-content/uploads/2017/10/slider1.png)
A slider containing sleep quality. For each sleep quality selected, show mean and median for each other variable. (*Source*: Qualtrics) [3]

# 5.0 Technical Description of Shiny Application
We loaded our data from several .csv files, which are located in /data. We are currently using dplyr and shiny, and we eventually plan on using ggplot2. Our analysis programs are located in /source. The question our project seeks to answer is "How does daytime physical activity affect sleep quality and duration?"

# 6.0 Conclusion
Our initial question was "What factors affect sleep quality and duration?" This question was too broad in scope. One of the datasets that we are using has hundreds of variables, many of which describe highly specific health situations and are not broadly applicable to most people. Due to time constraints, we had a lot of difficulty finding suitable variables to answer this initial question well. As we find relevant variables in the coming weeks, we plan on expanding the scope of our research question.

# 7.0 References
Sleep Data:
Dean DA 2nd, Goldberger AL, Mueller R, Kim M, Rueschman M, Mobley D, Sahoo SS, Jayapandian CP, Cui L, Morrical MG, Surovec S, Zhang GQ, Redline S. Scaling Up Scientific Discovery in Sleep Medicine: The National Sleep Research Resource. Sleep. 2016 May 1;39(5):1151-64. doi: 10.5665/sleep.5774. Review. PubMed PMID: 27070134; PubMed Central PMCID: PMC4835314.
Zhang GQ, Cui L, Mueller R, Tao S, Kim M, Rueschman M, Mariani S, Mobley D, Redline S. The National Sleep Research Resource: towards a sleep data commons. J Am Med Inform Assoc. 2018 May 31. doi: 10.1093/jamia/ocy064. [Epub ahead of print] PubMed PMID: 29860441.

Redline S, Sotres-Alvarez D, Loredo J, Hall M, Patel SR, Ramos A, Shah N, Ries A, Arens R, Barnhart J, Youngblood M, Zee P, Daviglus ML. Sleep-disordered breathing in Hispanic/Latino individuals of diverse backgrounds. The Hispanic Community Health Study/Study of Latinos. Am J Respir Crit Care Med. 2014 Feb 1;189(3):335-44. doi: 10.1164/rccm.201309-1735OC. PubMed PMID: 24392863; PubMed Central PMCID: PMC3977733.

Patel SR, Weng J, Rueschman M, Dudley KA, Loredo JS, Mossavar-Rahmani Y, Ramirez M, Ramos AR, Reid K, Seiger AN, Sotres-Alvarez D, Zee PC, Wang R. Reproducibility of a Standardized Actigraphy Scoring Algorithm for Sleep in a US Hispanic/Latino Population. Sleep. 2015 Sep 1;38(9):1497-503. doi: 10.5665/sleep.4998. PubMed PMID: 25845697; PubMed Central PMCID: PMC4531418.

# Appendix 1: Data Dictionary
[Descriptions of variables used.](https://github.com/hyperion32/info201-Final-Project/blob/master/data/hchs/datasets/hchs-data-dictionary-0.5.0-variables.csv)

# Appendix 2: Reflections

John: So far the project has been difficult to split up evenly between 3 people. Both Tianhao and Greyson have been very good teammates so far. I would say that my r skill is pretty poor and that I need to learn more about working collaboratively on github. Hopefully my skills with shiny will have improved by the time the next deliverable is due. I do not know what the rubric means by "positioning my development as a coder, thinker, innovator," so it is impossible to say how much working on this project has done on that front. In the future, I'll try to take a larger percentage of work in this project, because I feel like I didn't do quite as much as my other two teammates for P2.

Greyson: So far I’ve really enjoyed this project. Although, it did take us a while to figure out what problem we wanted to investigate. Once we figured out what problem we wanted to tackle, it was easy for us to continue on with the project. We were able to gain access to a very high quality data set that took the place of other data sets that we had access to. I found it frustrating trying to get the shiny application to work properly. I feel like there was a lot more background to shiny that would’ve been helpful to have been taught during class. In the future, I will be sure to plan the outline of the project better. I feel as if my team has worked very well together, but we have overcome the large blockers we’ve experienced. The collaboration aspect of this project, diving into shiny and R, and project management of this project has allowed me to grow as an individual. I look forward to the final project fair!



# Appendix 3: Use of Envisioning Cards
We used Envisioning Cards to help us define our goals of the project. Specifically, we used the Value Tensions card to reflect on the questions that we wanted to answer and the data that we wanted to analyze. This card involves the process of analyzing what values specific populations may be more responsive to. Other than this card, we used the Changing Hands and Indirect Stakeholder cards.


# Election_County_Project
> *Unearthing the patterns of US counties demographically and politically*

---

## ⚙️ Concepts Used

- [X] Exploratory Data Analysis (EDA)
- [X] Python (Pandas) Analysis / Querying
- [X] Dashboard / Data Visualization
- [X] Data Pipeline / ETL
- [X] API Data Pulling
- [X] Predictive Modeling (Surface Level)
- [X] Data Cleaning / Wrangling
- [X] End-to-End (multiple of the above)

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Project Tools](#3-project-tools)
4. [Repository Structure](#4-repository-structure)
5. [Data Workflow](#5-data-workflow)
6. [Data Model & Schema](#6-data-model--schema)
7. [Insights/Recommendations](#7-insights)
8. [Assumptions, Limitations, & Enhancements](#8-limitations--enhancements)
9. [Deliverables](#9-deliverables)
10. [Author](#10-author)

---

## 1. Project Overview

I have always been a fan of election results and the mapping that goes into displaying all of the votes coming in. I figured I would do a project that utilized historical results as well as statistics for demographics across US counties and try to connect and find relationships between these two buckets of data. In this way, the "recommendation" aspect of this project would be insights about how to win elections, who to pander to, etc. 

I first worked on finding the data to work with, finding a dataset from MIT that came from electiondata.dev. This dataset has entries for every county, major candidate, and voting totals of those between 2000 and 2024 in US elections. This dataset turned out to work quite well. I simplified it and cleaned it, fixing and standardizing county codes, deleting useless duplicates, consolidating all the different voting methods, making a more simplified final table. I then did some EDA queries, examining votes by party, votes by county, changes across election cycles, and creating a final table that we went on to use later that had just the major parties and their vote shares by election by county. This way we were able to create visuals and tables displaying margins of votes by county as well as swing in votes in each election cycle (how much are county politics changing). 

The second dataset I found was via the official census api, which uses the American Community Survey data. I used the 2024 data specifically in order to connect it with the election data from just 2024. I used several variables from this, like income, age, poverty, education, foreign born percentages. I made a dataframe out of this. 

I finally combined the election and demographic data in the final notebook and repeated the process, cleaning and consolidating the table before querying it for visuals in Matplotlib and useful tables. I mainly queried for connections between demographic variables and election results (how does education connect to political affiliations? income? age? etc.). I did this via scatter plots and correlation coefficients. This way, politicians can use this data to ponder about how to campaign and who to try to appeal to. I also studied counties specifically, determining what distinguishes demographics in counties that are blue or red. I also used a linear regression to see what counties went against the predicted political shares the most, which can tell us a lot too. I also explored demographic statistics statewide, as presidential elections are ultimately state battles. 

I then brought this data into Tableau, where I created maps to plot vote shares and swing by election cycle, as well as a map and scatterplot for 2024 demographics. I created more visuals too in Tableau for further EDA. These can be found on the final dashboard.  

All this code and implementation can be found in the python and dashboard sections. 

I expand on these in the insights section, so I highly recommend looking at full explanations there, but I found the following takeaways: 1. Politicians need to start trying to win over groups not typically associated with their parties if they want to win. 2. It has been said before, but more educated folks are almost always more "blue" or Democratic 3. Immigrants and people of color have a huge effect politically in the US, and this will only become more present over time. 3. Certain demographics are highly associated with parties, with younger, wealthier, more educated, less white folks typically Democratic and the reverse for Republicans. This is a reflection of the urban-rural divide politically in the US. 4. I also saw swings with demographic variables with each other (like how foreigners are more educated e.g.). 

This project was perhaps the most insightful, most thorough, and most interesting of the data projects I have done. It took a lot of work and taught me a lot, especially about Pandas and Matplotlib. 


---

## 2. Objectives


- **Primary Objective:** Identify correlations between demographics and political outcomes in US counties and states. 
- **Secondary Objective 1:** Create interactive 21st century US electoral maps by county. 
- **Secondary Objective 2:** Identify patterns and statistics about county swings in voting margins per election cycle. 
- **Secondary Objective 3:** Identify which demographic groups align with which political parties/candidates. 

---

## 3. Project Tools

### Tools & Technologies

| Category | Tool(s) Used |
|----------|-------------|
| Data Storage | [Python (Jupyter), CSV files, 2024 API Data from api.census.gov, Election CSV Data from electiondata.dev] |
| Data Processing | [Python] |
| Analysis | [Python, Tableau] |
| Visualization | [Tableau] |
| Version Control | [Git / GitHub] |
| Documentation | [Markdown, Comments in Jupyter Notebooks] |

---

## 4. Repository Structure

```
[project-root]/
│
├── data/                            # Data files
│   ├── raw/                         # Original, unmodified source data, folder contains files with raw data
│   ├── cleaned/                     # Cleaned and transformed data, folder contains files with cleaned data
│   
│
├── python/                               # Jupyter Notebook files 
│   ├── census_data_analysis.ipynb        # Jupyter notebook pulling Census API data and cleaning it, w/ comments.
│   ├── combined_data_analysis.ipynb      # Final Jupyter notebook that combines electoral and census data to find connections and patterns                                           with exploratory data analysis, including comment documentation about discoveries and thinking. 
│   ├── election_data_analysis.ipynb      # Jupyter notebook that takes electoral data, cleans it, and explores it, w/ comments.
│   ├── README.md                         # More info about the Python section
│   
│
├── dashboard /                                        # Tableau section
│   ├── Tableau_Dash_Screenshot                        # Screenshot of the final dashboard
│   ├── README.md                                      # Link to the interactive Tableau dashboard and more info
│   ├── Tableau Embed Code                             # The Tableau embed code to open the dash in an external webpage
│   ├── US_County_Election_Demographic_Analysis.twbx   # The full Tableau workbook
│
│
│
└── README.md                        # You are here, information about every aspect of the project and repository. 
```


---

## 5. Data Workflow


1. **Source:** Data came from two places, first a MIT election dataset, and another dataset from a government census based on the American Community Surgey. 
2. **Ingestion:** I took these datasets, converted them to Pandas dataframes, and worked with them in Jupyter notebooks. 
3. **Cleaning:** For full thought processes, see the Jupyter notebooks themselves for documentation. I added columns, removed certain rows, combined columns into new ones, changed column data types, examined null values, examined duplicates and fixed them, etc. 
6. **Analysis:** I did preliminary analysis with Pandas and Matplotlib, merging the two datasets on county FIPS code to explore connections. The combined_data_analysis notebook under the python folder is where most of this happened. I also mapped things out further with Tableau. I used aspects of Tableau like filters and calculated fields to visualize data. 
7. **Output:** I ended with both cleaned datasets that could be analyzed further, and my own interactive Tableau dashboard with maps and charts galore based on the data. 

---

## 6. Data Model & Schema

### Most Relevant Tables and Metrics

### Dataset / Table: Election Data

I started this project by analyzing a dataset that I got from an MIT dataset from electiondata.dev. I downloaded a CSV that catalogued information about votes, candidates, party, county, state, etc. from 2000 - 2024 in the US. I took this, created a pandas dataframe to clean it how I wanted (removing certain rows, adding and dropping certain columns, etc.), and find trends and cool data points from the election data. Full thought processes and takeaways are within the comments of the Jupyter notebooks themselves. 

> **Row count (approx.):** 90000+ (for election records 2000-2024) 

### Dataset / Table: Census Data

I pulled the official 2024 American Community Survey data from api.census.gov and created a dataframe out of this. I took specifically demographic variables like income, education, age, poverty levels, foreign born percentages, population, and obviously county and state. I cleaned this a bit, adding some columns and such. I did not do much EDA with this notebook because I look at demographic information in the final notebook


> **Row count (approx.):** 3100+ (for US counties)


### Dataset / Table: Combined Data
I basically merged the two aforementioned datasets, creating one cohesive picture that has both electoral vote counts and demographic statistics by county. I used only the 2024 election data in this case though. I manipulated the data how I wanted as before, and did a lot of EDA on this data. I created visuals, tables, rankings, and used a predictive model to analyze discrepancies. As before, I documented my thought processes and insights in the comments of the notebook itself. 



> **Row count (approx.):** 3100+ (for US counties) 


---

## 7. Insights and My Recommendation

**My Recommendation to Politicians: Target the groups that your party is not typically aligned with.**
If you are a Dem, you know you are going to easily get certain crowds, like people of color, city dwellers, most women usually, etc. But there are certain groups that never go your way, more rural folks, white men, older people, even certain immigrant groups like Latinos sometimes can sway. Target these groups in campaigns. Winning over these groups could make the difference. 
Similarly, for Republicans, try to win over more women, people of color, younger folks, etc. This is by the way what I believe certain conservative pundits have tried to do in recent years, like Charlie Kirk, who attempted to win over younger men and women. 
In a country that is somehow so tight politically, winning over these untraditional groups may be the only way to win. 


**Insight 1: There are certain demographic variables that correlate strongly with political trends.**
In querying this data, there were certain trends and correlations that I kept seeing pop up. Democratic counties are typically more educated, younger, more wealthy, more foreign, and have a bit more unemployment. I would chalk this up to the clear fact that cities and more urban population centers are typically blue, whereas rural areas are typically red, hence why election maps often look so red despite the races being very close. For example, I found that Democrat counties on average have 131000 people whereas Republican ones have about 23000. 

**Insight 2: It has been said before, but more education almost always means more democratic.** 
For Democrats this is proof of a clear difference in intelligence and critical thinking between parties, i.e. education teaches you to think and consider different perspectives. For Republicans it is proof that educational institutions turn students "woke". Naturally, more rural areas lead to less education opportunity, less exposure to others, other beliefs, etc. This would naturally lead to a more conservative worldview. 

**Insight 3: Immigrants have a large effect on US politics, and this will continue to become larger and larger.**
This goes without saying, but it is definitely influential. What we saw in 2024 was an election where Hispanics heavily swung red (despite traditionally being more democratic). And in the recent 2026 midterms, we saw a massive blue Texas win, signaling (I would guess) the reverse of 2024 happen. I state this also because with more and more immigration and intermixing, the US will become less and less white, so politicians will (and already do) try to pander to these ethnic groups (for example there are tons of Asian immigrants in California). 

**Insight 4: Demographic variables also swing with each other in certain ways.**
I not only studied the relation of demographics to politics, but also demographics to demographics. I found that education and income were very correlated (which makes obvious sense), as well as foreign born percentages and population in general (cities and more populated areas naturally have more immigration), education and foreign born percentage (a lot of immigrants stress the importance of getting a good education), and a negative correlation with age and foreign born percentage (many US communities are older and whiter, which are also typically more Republican). 

**Insight 5: The US is a massive and disconnected sprawl politically, but your vote matters! Do not let them take it away.**
I wanted to tack this on to the end to reinforce that studying these trends is very difficult. The US has 50 states, with 2 not even being connected to the mainland, as well as DC which is "kind of" a state, and territories like Puerto Rico and Guam which are also "semi" states. There are different methods of voting, voting rules, access to voting. Certain people in power (especially conservatives) have employed various methods to restrict access to voting (something also done in authoritarian states) as well as Gerrymander districts to manipulate voting results. These strategies are inherently antidemocratic, and I want to reinforce that the beauty of this nation is the fact that people have a say. To restrict this is to be anti-American and anti-progress. 

Do not let people in power take away your ability to make your voice heard. 




---

## 8. Limitations, & Enhancements

### Limitations and Enhancements
- I did not really address third parties (which are relatively irrelevant in American politics anyway), and focusing on those might have been interesting. 
- I have said before but Tableau Public is potentially limited, as the paid app has more expansive features. It gets the job done though.
- There was a ton of nuance with the data which was sometimes hard to tease out. Counties work different ways (districts in Alaska, parishes in Louisiana), and there are tons of different voting methods that confused things, demographic variables that sometimes had extreme skew. It was just a very complicated process at times, so I usually decided on whatever led to the most simple and concise solution.
- There are some issues with the maps on Tableau. Some of them have limited Alaska coverage (I think an issue with the county FIPS codes). I decided to just focus on contiguous US mainly for simplicity. 


---

## 9. Deliverables

| Deliverable | Location |
|-------------|-------------|
| Full Python Files  | [`Python Files`](python) |
| Final Tableau Dashboard | [`Final Dashboard`](https://public.tableau.com/views/USCountyandElectionAnalysis/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)) |
| Full Tableau Workbook | [`Full Workbook`](dashboard//US_County_Election_Demographic_Analysis.twbx) |
| Dashboard Image | [`Dashboard Image`](dashboard/Tableau_Dash_Screenshot) |
| Cleaned Datasets | [`Cleaned Datasets`](data/cleaned) |

---

## 10. Author

**[Cooper Phillips]**
[Data Analyst]

- 🔗 [www.linkedin.com/in/cooper-phillips-a84404328]
- 💼 [(https://github.com/CooperP7)]
- 📧 [cooperjp1221@gmail.com]

---

*Last updated: [December 2026]*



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

FILL IN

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

## 7. Insights


**Insight 1: There are certain demographic variables that correlate strongly with political trends.**
FILL IN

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



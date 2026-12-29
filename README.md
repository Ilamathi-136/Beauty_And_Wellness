# Beauty and Wellness

*Data Science Internship – Skincare Review Sentiment Analysis*

By *Ilamathi M*

## About this project

When people buy skincare products online, they often leave a star rating and a written review. Companies get thousands of these reviews, and nobody has time to read them all.

In this project, I use simple data science methods to:

- sort reviews into *positive, **negative* and *neutral*
- find what customers *like* most (for example texture, smell, results)
- find what customers *complain* about most (for example packaging, price, delivery)

## Week 1: Problem definition

In Week 1, I chose the business problem and made a plan. The report covers:

- why this topic matters in the beauty industry
- my research questions and hypotheses (guesses to test)
- the data I need
- my step-by-step plan and the tools I will use

📄 *Report:* [Week 1 – Skincare Sentiment Analysis Report](Week1_Skincare_Sentiment_Analysis_Report_Simple.pdf)

## Week 2: Data sourcing strategy

In Week 2, I looked for public data that can support this project and planned how to use it.

*What I did*

- Explored sources such as Kaggle, Amazon Reviews 2023, Open Beauty Facts, Reddit, Google Trends, data.gov.in and WHO
- Listed eight sources with links and compared them on how easy they are to access, how often they are updated, how reliable they are, and their pros and cons
- Chose the *Sephora Products and Skincare Reviews* dataset as my main source, because it has both review text and star ratings
- Planned to use a small Amazon Beauty sample to cross-check my results

*What the report also covers*

- Key variables in the data
- Plan for exploring the data: basic statistics and charts (histograms, box plots, word clouds, heatmaps)
- Statistical methods: correlation, t-test and chi-square
- How the data will help test my Week 1 hypotheses
- Cleaning steps: removing duplicates, handling missing values, fixing data types and cleaning text
- Quality of each source and limitations, such as biased reviews and mostly US-based data

This work is the base for Week 3, where I will clean the data and run VADER sentiment analysis.

### Week 2 files

- 📄 [Week 2 – Data Sourcing Strategy.docx](Week2_Data_Sourcing_Strategy.docx) – the full report (downloads when clicked; open it in Word or Google Docs)
- 📊 [sources_list.csv](sources_list.csv) – list of data sources with links, pros and cons
- 📓 [week2_eda.ipynb](week2_eda.ipynb) – starter notebook that loads the Sephora data and makes first charts

## Tools

- Python (Google Colab / Jupyter Notebook)
- Pandas – cleaning the data
- Matplotlib and Seaborn – making charts
- NLTK (VADER) – finding if a review is positive or negative
- GitHub – saving my work

## Selected dataset

Sephora Products and Skincare Reviews (Kaggle). I will confirm the licence before using it.

## Progress

| Week | Task | Status |
|------|------|--------|
| 1 | Problem definition and plan | ✅ Done |
| 2 | Data sourcing strategy and EDA plan | ✅ Done |
| 3 | Clean data, VADER sentiment scoring | ⏳ Coming next |

## Week 3: Data cleaning and preprocessing pipeline

This week I designed a data cleaning and preprocessing pipeline for my skincare review sentiment analysis project. Raw review data has problems like missing values, duplicate rows, wrong data types, inconsistent labels, messy text and outliers, so it has to be cleaned before any analysis. My report explains ten pipeline steps with a flowchart and the reason behind each step: loading raw data, inspecting it, removing duplicates, fixing data types, handling missing values, standardizing categories, cleaning text, detecting outliers with the IQR method, adding flag columns, and scaling the data.

I also explain the Python libraries I will use, such as pandas, NumPy, regex, NLTK, scikit-learn and rapidfuzz, and why they suit each task, with pseudo-code and Python examples. One idea in my plan is to flag questionable reviews, for example reviews written after getting a free product, instead of deleting them, so I can test later if the results change. The report also covers how I will document the process (cleaning log, data dictionary, functions, requirements file and Git) so the work can be repeated, and how clean data will improve the sentiment analysis and modelling in the next weeks.

## Week 3 files
- 📄[ Week3_Data_Cleaning_Pipeline.docx](Week2_Data_Sourcing_Strategy.docx)– the full report
- 📓 [Knotebook.ipynb](Knotebook.ipynb) – notebook that runs the cleaning steps and saves the cleaned data
- 📋 [requirements.txt](requirements.txt) – Python libraries used

Progress table row to change: | 3 | Data cleaning and preprocessing pipeline | ✅ Done |

## Week 4: Exploratory data analysis and feature engineering

This week I planned and started the exploratory data analysis (EDA) of my skincare review data, and designed new features that can help later models. The EDA plan moves from simple to complex: one variable at a time, then two variables, then many variables, followed by text analysis of common words and phrases and time analysis of monthly trends. I chose statistical tests that suit review data, such as Spearman correlation, Kruskal-Wallis and chi-square with effect size, because ratings are ordinal and prices are skewed.

For feature engineering, I listed more than twenty new features: VADER sentiment score, the gap between star rating and text sentiment, writing style (length, capital letters, exclamation marks), topic flags for texture, smell, packaging, price, breakouts and hydration, price tiers, smoothed brand average rating, review helpfulness, reviewer profile completeness, season and interaction variables. I also added code examples for normalization, encoding and interactions, and notes on avoiding data leakage.

The report ends with a sample business scenario, where a brand launching a serum for sensitive skin uses these features to decide on packaging, price tier, ingredients and launch timing. The repository has the report and a notebook that runs the EDA and builds the features.

### Week 4 files

- 📄 [Week4_EDA_Feature_Engineering.docx](Week4_EDA_Feature_Engineering.docx) – the full report
- 📓 [Week 4 Kaggle Notebook](https://github.com/Ilamathi-136/Beauty_And_Wellness/blob/main/week%204%20kaggle.ipynb) – EDA charts, statistical tests and feature engineering

Progress table row to change: `| 4 | EDA and feature engineering | ✅ Done |`

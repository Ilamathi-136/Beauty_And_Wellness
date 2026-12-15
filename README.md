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

- 📄 [Week 2 – Data Sourcing Strategy.docx](Week2_Data_Sourcing_Strategy .docx) – the full report (downloads when clicked; open it in Word or Google Docs)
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

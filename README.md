# Beauty and Wellness

**Data Science Internship – Skincare Review Sentiment Analysis**

By **Ilamathi**

## About this project

When people buy skincare products online, they often leave a star rating and a written review. Companies get thousands of these reviews, and nobody has time to read them all.

In this project, I use simple data science methods to:

- sort reviews into **positive**, **negative** and **neutral**
- find what customers **like** most (for example texture, smell, results)
- find what customers **complain** about most (for example packaging, price, delivery)

## Week 1: Problem definition

In Week 1, I chose the business problem and made a plan. The report covers:

- why this topic matters in the beauty industry
- my research questions and hypotheses (guesses to test)
- the data I need
- my step-by-step plan and the tools I will use

📄 **Report:** [Week1_Skincare_Sentiment_Analysis_Report_Simple.docx](Week1_Skincare_Sentiment_Analysis_Report_Simple.docx)

## Week 2: Data sourcing strategy and initial analysis planning

This repository contains my Week 2 work on data identification, sourcing strategy and initial analysis planning for the beauty and wellness theme. My project is skincare review sentiment analysis, where I sort customer reviews into positive, negative and neutral and find what customers like and complain about most.

In Week 2, I looked for public data that can support this problem. I explored sources such as Kaggle datasets, Amazon Reviews 2023, Open Beauty Facts, Reddit, Google Trends and government portals like data.gov.in and WHO. I made a list of eight sources with links and compared them on accessibility, update frequency, reliability, pros and cons. I selected the Sephora Products and Skincare Reviews dataset as my main source because it has both review text and star ratings, and I plan to use a small Amazon Beauty sample to cross-check the results.

The report also explains my key variables, my plan for exploratory analysis including descriptive statistics, charts like histograms, box plots, word clouds and heatmaps, and statistical methods like correlation, t-test and chi-square. I explained how the data will help test my Week 1 hypotheses and listed the cleaning steps such as removing duplicates, handling missing values, fixing data types and cleaning text. I also assessed the quality and relevance of each source and noted limitations like biased reviews and US-focused data. This work is the base for Week 3, where I will clean the data and run the VADER sentiment analysis.

### Week 2 files

- 📄 [Week2_Data_Sourcing_Strategy(2).docx](Week2_Data_Sourcing_Strategy (2).docx) – the full report
- 📊 [sources_list.csv](sources_list.csv) – list of data sources with links, pros and cons
- 📓 [week2_eda.ipynb](week2_eda.ipynb) – starter notebook that loads the Sephora data and makes first charts

## Planned tools

- Python (Google Colab / Jupyter Notebook)
- Pandas – cleaning the data
- Matplotlib and Seaborn – making charts
- NLTK (VADER) – finding if a review is positive or negative
- GitHub – saving my work

## Selected dataset

Sephora Products and Skincare Reviews (Kaggle) – I will confirm the licence before using it.

## Progress

| Week | Task | Status |
|------|------|--------|
| 1 | Problem definition and plan | ✅ Done |
| 2 | Data sourcing strategy and EDA plan | ✅ Done |
| 3 | Clean data, VADER sentiment scoring | ⏳ Coming next |

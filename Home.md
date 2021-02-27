# Increment: 01

## Team Members:
### Chaturvedi Devna
### Yarava Yugandhar
### Gundumogula Mani Sai
### Muppalla Gireesh Kumar


## Project Title:
Analysis of Covid Impact on Job in different sectors

## Goals and Objectives:

## Motivation:
In this Covid-19 situation, we come to know that work professionals around the globe have lost lot of jobs in many sectors including IT, Hardware, Banking, Financial, Telecom and Health care. But the actual statistics are different from the official count. The key factors will be handling the sheer amounts of data and gaining insights from it. Using Apache Spark, one of the awesome frameworks that can manage big data in real-time and perform various analyses.

## Objectives: 
The main idea of this project is to do a scoop increments from traditional database systems like MYSQL and Integrating with Spark. The data source of our system is Twitter on hashtag basis, and we would be using SNS scrapper of python library to collect the data. And then we would be applying transformation and actions on RDD’s for statistics.

## Features:
The project’s features include collecting real-time tweets from twitter api wrapper called SNScrpe, performing ETL (Preprocessing the data, extracting necessary only the content and loading the information to HDFS and from there to Hive), and using NLP framework TextBlob to predict the sentiment for each tweet related to job and covid. We to inject the tweets data into HDFS and implement Hive, SQL queries and we are using Sqoop to transfer data between SQL and HDFS.

## Significance:
For sentiment analysis we are using a existing NLP library (TextBlob) to predict the sentiment of the tweets. Use spark to write queries on visualization using matplotlib.

## Implementation:
1. Collect the data from tweets using SNScrape
2. Import the collected tweet data into hive from HDFS.
3. Export the data into RDBMS using Sqoop.
4. Using Sentiment analysis from collected tweets.
5. Use spark SQL to write queries and visualize (bar graphs/pie charts etc) the results using matplotlib in python.

## References:
1.	https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/intro-to-tweet-json
2.	https://spark.apache.org/docs/latest/

## Proposal:

The five chapters of our story-driven experimental learning are: 1) life; 2) data; 3) the scientist and AI; 4) users; and 5) the society. The overall storyline focuses on “5W + H”: Who is it about? What happened? When did it take place? Where did it take place? Why did it happen? How did it happen. For each chapter, we designed a story framework to guide learners to create their own stories (assignments).
In addition to the four stories, two calibrations are added to highlight the importance of iterations and experimentations. See Figure 1 for flow of the entire process.
 
## Who are the people or communities in need of help?
The workforce who are an inevitable part of the society, having an impact on the economy of the country and the organizations can benefit from the analysis and making them aware that how the COVID-19 has  required millions to work from home affected work productivity, creativity, and innovation. Young people are concerned about the future and their place within it, millions of students who are looking out for jobs in various sectors of the industry need help.

## What problem happened to them?
The covid-19 pandemic started affecting the global economy and the workforce hardly in March 2019, and continues to affect the global workforce and different sectors of the telecom as well as health sectors As per International Labor organization the updated estimates and analysis suggest that there have been 8.8% of global working hours losses in 2020 as compared to the fourth quarter of 2019 which is equivalent to 255 million full-time jobs.

## When did the problem take place?
The pandemic covid-19 hit hard in March, affecting millions of people encapsulating a major workforce of the society. The workforce involved full-time employees, contractors, healthcare workers. The effects of pandemic had both pros and cons depending on the type of workforce getting impacted.

## Where means two things: 1) The environment and settings that the people or the community is living in, and 2) the place/location where the problem take place.
It doesn’t matter whichever is the sector the entire world and all the sectors have been severely impacted; the degree of impact may differ. As per an ILO report.
There are certain sectors in the world although who have been hit worst as per the reports from International labor organization. The top 4 sectors are food and accommodation. Retail and wholesale, business services and administration and manufacturing.

## Why means the possible causes and/or origin of the problem?
Several concerns are building up related to the staffing for full-time employees, as well as new graduates who are exploring the job industry, looking for full-time, part-time or contracting jobs. A slowdown in recruiting can have decremental affects  on the future pipeline of skilled workforce.

## How: If you would like, you can add a dimension of how. How did it happen? Sometimes, the answer to how can be covered by what, when and where.
The magnitude of job loss in March and April 2020 has been severe in magnitude. In the initial period of the crisis, people expected hopes for recovery. However, since the pandemic has continued breaking the bonds between employer-employee aggravating the economic and social damage. Telecom industries workforce were laid off because of demand or supply one of the reason being their employers’ continued operation depended on other jobs that cannot be done remotely.




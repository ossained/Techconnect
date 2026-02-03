# Data Engineer Job Listings ETL Pipeline
## Overview
I built this project to practice and demonstrate real-world data engineering skills by creating a complete ETL pipeline from scratch.

The pipeline scrapes Data Engineer job listings from the UK government’s Find a Job website, cleans and enriches the data, and loads it 
into a PostgreSQL database for analysis. This project reflects how I approach data problems end-to-end: from raw data extraction to structured storage.

## Why I Built This

### I wanted to:

* Work with real, messy web data

* Practice web scraping and data transformation

* Build a database ready pipeline, not just a script

* Showcase skills relevant to data engineering and analytics roles


## Tech Stack

* Python

* Requests – for sending HTTP requests

* BeautifulSoup – for parsing HTML

* Pandas – for data cleaning and transformation

* SQLAlchemy – for database connection

* PostgreSQL – for data storage

* python-dotenv – for managing credentials securely

## Data Source

Website: Find a Job (DWP UK)

Search keyword: Data Engineer

Pages scraped: 20 pages

## How the Pipeline Works
### 1. Extraction

I send HTTP requests to the job search pages and parse the HTML using BeautifulSoup.
For each job listing, I extract:

* Job title

* Company name

* Location

* Salary 

* Posting date

* Job link

The script supports pagination, allowing me to scrape multiple pages in one run.

### 2. Transformation

Using Pandas, I clean and enrich the dataset:

Converted posting dates to datetime format

Filled missing salary values with "unspecified"

Extracted the city from the location field

Created a derived experience_level column based on keywords in job titles:

* Entry

* Junior

* Senior

* Lead

* Manager

* Head

* Principal

These transformations make the data easier to analyze and more useful for insights.

### 3. Loading

I load the transformed data into a PostgreSQL database:

Database credentials are stored securely in a .env file

SQLAlchemy is used to manage the database connection

## What This Project Demonstrates

* End-to-end ETL pipeline development

* Web scraping with pagination

* Data cleaning and enrichment

* Secure handling of credentials

* Loading structured data into PostgreSQL

* Writing production style, readable Python code

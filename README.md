# Google-Play-Store-Apps-Statistical-Analysis-and-Visualization-using-Python

## 1. Project Overview

The Google Play Store is one of the largest platforms for Android applications, offering apps across various categories, including education, entertainment, business, gaming, and lifestyle.

This project focuses on analysing Google Play Store applications and their associated user reviews to understand app characteristics, installation patterns, ratings, pricing, and user sentiments.

The project uses two datasets: Google Play Store App Data and Google Play Store User Reviews Data.

The initial phase focuses on data cleaning and preprocessing using Python and Pandas to improve data quality, consistency, and reliability. The cleaned datasets will subsequently be used for Exploratory Data Analysis (EDA) and visualisation to discover meaningful patterns and insights.

## 2. Project Objectives

The primary objectives of this project are:

- Understand the structure and characteristics of Google Play Store application data.
- Examine application ratings, categories, installation counts, sizes, and pricing.
- Explore user reviews and sentiment information.
- Identify and handle missing values, duplicate records, and inconsistent data.
- Correct data types and standardise data formats.
- Detect and handle invalid values and statistical outliers.
- Create meaningful derived features to support further analysis.
- Prepare reliable datasets for Exploratory Data Analysis.
- Discover meaningful patterns and insights from application and user review data in the later stages.

## 3. Datasets Used

Two datasets are used in this project.

### Dataset 1: Google Play Store App Data

Contains information about applications available on the Google Play Store.

**Key Attributes:**

| Attribute | Description |
|---|---|
| App | Name of the application |
| Category | Application category |
| Rating | Average user rating |
| Reviews | Number of user reviews |
| Size | Application size |
| Installs | Number of installations |
| Type | Free or Paid |
| Price | Application price |
| Content Rating | Age suitability classification |
| Genres | Application genre |
| Last Updated | Date of the latest update |
| Current Ver | Current application version |
| Android Ver | Minimum Android version required |

### Dataset 2: Google Play Store User Reviews

Contains user feedback and sentiment information associated with Google Play Store applications.

**Key Attributes:**

| Attribute | Description |
|---|---|
| App | Name of the application |
| Translated_Review | User review translated into English |
| Sentiment | Positive, Negative, or Neutral |
| Sentiment_Polarity | Sentiment score ranging from -1 to +1 |
| Sentiment_Subjectivity | Subjectivity score ranging from 0 to 1 |

## 4. Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Programming and data processing |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical data visualisation |

## 5. Project Workflow

The project follows a structured data analytics workflow:

**Phase 1: Problem Definition and Dataset Selection**
- Define the project objectives.
- Identify the datasets.
- Understand the available attributes and their relevance.

**Phase 2: Data Cleaning and Preprocessing**
- Inspect the datasets.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Correct data types and inconsistent formats.
- Handle invalid entries.
- Identify and treat outliers using the IQR method.
- Create additional features.
- Validate the cleaned datasets.

**Phase 3: Exploratory Data Analysis (EDA) – Upcoming**
- Analyse application categories and ratings.
- Examine installation and pricing patterns.
- Explore relationships between application attributes.
- Analyse user sentiment and review patterns.

**Phase 4: Data Visualisation – Upcoming**
- Create appropriate charts and graphs.
- Identify trends, patterns, and relationships.
- Present important findings through visualisations.

**Phase 5: Insights and Conclusion – Upcoming**
- Interpret the analytical findings.
- Summarise important observations.
- Present conclusions based on the analysis.

## 6. Data Cleaning and Preprocessing

The initial datasets were inspected to understand their structure, data types, missing values, and data quality issues.

The following preprocessing activities were performed:

| Cleaning Activity | Description |
|---|---|
| Data Inspection | Examined dataset dimensions, structure, column names, and data types |
| Missing Value Handling | Identified missing values and handled them using suitable techniques |
| Duplicate Removal | Identified and removed duplicate records |
| Data Type Conversion | Converted numerical and date-related columns into appropriate data types |
| Data Standardisation | Standardised inconsistent values and formatting |
| Invalid Value Handling | Identified and handled invalid entries and values outside acceptable ranges |
| Outlier Treatment | Identified potential outliers using the IQR method and applied capping where appropriate |
| Feature Engineering | Created additional features, including installation categories |
| Data Validation | Verified the cleaned datasets for consistency and completeness |

## 7. Data Cleaning Results

After preprocessing, two separate cleaned datasets were prepared.

| Dataset | Original File | Cleaned File |
|---|---|---|
| Google Play Store App Data | Google_Playstore_Data_Uncleaned.xlsx | Google_Playstore_Data_Cleaned.xlsx |
| Google Play Store User Reviews | googleplaystore_user_reviews_Uncleaned.xlsx | Google_Playstore_UserReview_Data_Cleaned.xlsx |

The preprocessing stage improved the overall data quality by addressing missing values, duplicate records, inconsistent formats, invalid entries, and data type issues.

The cleaned datasets are now prepared for further exploratory analysis.

## 8. Repository Structure

```text
Google-Play-Store-Analysis/
│
├── Google_Playstore_Data_Uncleaned.xlsx
│
├── googleplaystore_user_reviews_Uncleaned.xlsx
│
├── Google_Playstore_Data_Cleaned.xlsx
│
├── Google_Playstore_UserReview_Data_Cleaned.xlsx
│
├── Google_PlayStore_App_Analysis.ipynb
│
└── README.md
```

## 9. Expected Outcomes

Upon completion of all project phases, the analysis aims to:

- Identify popular application categories based on installation counts.
- Understand the distribution of application ratings.
- Examine the relationship between ratings, reviews, and installations.
- Compare free and paid applications.
- Explore application pricing and size patterns.
- Understand user sentiment distribution across applications.
- Identify common themes and patterns in user reviews.
- Generate meaningful insights into Google Play Store applications and user preferences.

## 10. Project Status

| Project Phase | Status |
|---|---|
| Problem Definition and Dataset Selection | Completed |
| Data Cleaning and Preprocessing | Completed |
| Exploratory Data Analysis | Upcoming |
| Data Visualisation | Upcoming |
| Insights and Conclusion | Upcoming |

## 11. Conclusion

This project begins with the preparation and cleaning of Google Play Store application data and user review data using Python.

Data cleaning and preprocessing are essential steps in ensuring that the datasets are consistent, reliable, and suitable for further analysis.

The two cleaned datasets provide a foundation for the next stages of the project, which will focus on exploratory data analysis, visualisation, and extracting meaningful insights into application performance and user sentiment.

## Author

**Arathi CK**

Data Analytics Project

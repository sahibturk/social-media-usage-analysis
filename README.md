Global Social Media Usage Analysis
1. Introduction
Social media has transformed how people communicate, do business, and consume content.
The purpose of this project was to explore global social media usage patterns and answer questions like:

Which platforms are most popular?

How much time do users spend daily on different platforms?

What is the distribution of verified vs. non-verified accounts?

Which countries have the highest engagement?

How has social media adoption changed over the years?

The dataset contains account-level information including platform, country, daily time spent, verification status, and joining date.

2. Dataset Overview
Columns:

Platform – Name of the social media platform (Instagram, LinkedIn, etc.)

Owner – Account name (not relevant for analysis)

Primary Usage – Type of use (Business / Personal)

Country – Country of the account owner

Daily Time Spent (min) – Average daily time spent on the platform

Verified Account – Yes / No

Date Joined – Date the account was created

Size: Rows × 7 columns
Missing Values: None

3. Tools & Libraries Used

Python – Data analysis and visualization
Pandas – Data loading, cleaning, and aggregation
Matplotlib – Visualization
NumPy – Numerical operations

4. Analysis & Insights

4.1 Platform Popularity

Counted the total number of users per platform
Instagram and LinkedIn emerged as the most popular platforms in the dataset

4.2 Average Daily Time Spent per Platform

Grouped data by platform and calculated the average time spent
TikTok and Instagram showed the highest daily engagement times

4.3 Verified vs. Non-Verified Accounts

Calculated the percentage of verified accounts per platform
Verified accounts were less than 10% for most platforms

4.4 Country-Wise Usage

Identified the top 5 countries with the most users
USA, India, and UK ranked highest in usage
Compared average daily time spent across top countries

4.5 Joining Trends

Extracted the year from the Date Joined column
Found a significant increase in account creation after 2018

5. Visualizations

Bar Charts – Platform popularity, country usage
Stacked Bar Chart – Verified vs. Non-Verified accounts per platform
Line Chart – Yearly joining trend
Pie Chart – Overall verified vs. non-verified accounts distribution

6. Conclusion

Social media adoption continues to grow, especially in developing countries
Entertainment-focused platforms attract higher daily engagement
Verified accounts remain rare, suggesting exclusivity
These insights can help marketers, businesses, and policymakers better understand and target audiences

7. How to Run the Project
Clone this repository
Install dependencies:

pip install pandas matplotlib numpy
Place the dataset CSV in the project folder

Run the Python script or Jupyter Notebook


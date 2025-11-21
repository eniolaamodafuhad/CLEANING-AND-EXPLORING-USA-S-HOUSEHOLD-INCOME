# CLEANING AND EXPLORING USA HOUSEHOLD INCOME

## Table of Content
  - [Data Source](#data-source)
  - [Tools](#tools)
  - [Objective](#objective)
  - [Data Cleaning and Preparation](#data-cleaning-and-preparation)
  - [Analysing the data](#analysing-the-data)
  - [Limitations](#limitations)
  - [Results and Findings](#results-and-findings)
  - [Recommendations](#recommendations)

### Data Source
The `USHouseholdIncome (1).csv` and `USHouseholdIncome_Statistics (1).csv` were downloaded from Kaggle.com, and both files have been attached within.

### Tools
- Microsoft Excel
- MySQL

### Objective
The goal of this project is to explore and analyze the household income data across the United States, focusing specifically on the **average mean** and **median** household income for each state. By doing this, I aim to identify patterns of income inequality across the states, highlighting both the lowest and highest income averages. This analysis can help policymakers, researchers, and the general public better understand the state of household incomes in the U.S.

### Data Cleaning and Preparation
- After uploading `USHouseholdIncome_Statistics (1).csv`, I realized there was an error in one of the column names.
  
  <p></p>
  <img width="1467" height="582" alt="image" src="https://github.com/user-attachments/assets/d467bf89-611f-4920-bcc6-21f383c6f585" />
  <p></p>
  
- To rename the column `ï»¿id` to `id` in the `us_household_income_statistics` table, I used the following SQL query:

  ```sql
  ALTER TABLE us_project.us_household_income_statistics
  RENAME COLUMN `ï»¿id` TO `id`;

- To handle duplicate `ids` in the `USHouseholdIncome (1).csv`, I identified the rows with duplicate `id` values using the following query:

  ```sql
  SELECT row_id, id
  FROM us_project.us_household_income
  WHERE id IN (
      SELECT id
      FROM us_project.us_household_income
      GROUP BY id
      HAVING COUNT(id) > 1
  )
  ORDER BY id;
  
<p></p>
<img width="1444" height="661" alt="image" src="https://github.com/user-attachments/assets/b213e8ec-4b46-4771-a57c-c119e8e025be" />

Then I deleted the duplicates accordingly.

- I also identified and fixed irregular data entries, such as the state "Alabama" being entered in lowercase. The query to find these entries was:

  ```sql
  SELECT * FROM us_project.us_household_income
  WHERE LOWER(state_name) = 'alabama';
  
After reviewing these rows, I corrected any inconsistencies.

<p></p>
<img width="1445" height="407" alt="image" src="https://github.com/user-attachments/assets/1716a945-9e19-4452-a600-12bd4a128430" />
<p></p>

- One of the issues discovered was a mistyped value in the Type column, where "Boroughs" was spelled incorrectly as "Borough". This was fixed using the query:

  ```sql
  UPDATE us_project.us_household_income
  SET Type = 'Borough'
  WHERE Type = 'Boroughs';

<p></p>
<img width="1660" height="504" alt="image" src="https://github.com/user-attachments/assets/8f34cee9-3f9a-4abe-b07f-48ef56b417f6" />
<p></p>

- To combine the two tables and pull relevant data for the analysis, I executed the following join query; this query merged data from the us_household_income and us_household_income_statistics tables, filtering out rows with a mean value of zero.
  
  ```sql
  SELECT u.state_name, county, type, `primary`, mean, median FROM 
  us_project.us_household_income u
  JOIN us_project.us_household_income_statistics us
  ON u.id = us.id
  WHERE mean <> 0;

<p></p>
<img width="1652" height="547" alt="image" src="https://github.com/user-attachments/assets/c37796b8-c633-4c1c-993b-7e0343febe22" />
<p></p>

### Analysing the data
- To identify the least 5 states with the lowest average mean and median household incomes, I used this query:

  ```sql
  SELECT u.state_name, AVG(mean), AVG(median)
  FROM us_project.us_household_income u
  JOIN us_project.us_household_income_statistics us
  ON u.id = us.id
  WHERE mean <> 0
  GROUP BY u.state_name
  ORDER BY 2 ASC
  LIMIT 5;


This query calculated the average mean and median for each state and sorted the results in ascending order.


<p></p>
<img width="1682" height="755" alt="image" src="https://github.com/user-attachments/assets/fa3706a0-8633-40e1-bc0b-dafef5b7e83b" />
<p></p>

- Conversely, to find the top 5 states with the highest average mean income:

  ```sql
  SELECT u.state_name, AVG(mean), AVG(median)
  FROM us_project.us_household_income u
  JOIN us_project.us_household_income_statistics us
  ON u.id = us.id
  WHERE mean <> 0
  GROUP BY u.state_name
  ORDER BY 2 DESC
  LIMIT 5;

<p></p>
<img width="1685" height="960" alt="image" src="https://github.com/user-attachments/assets/d02fcf71-9add-441a-97ff-dcf8542cea73" />
<p></p>

### Limitations
While conducting this analysis, there were several obstacles and limitations:
  - **Missing Data:** Some rows had missing or null values, which affected the completeness of the analysis. Data imputation was used in some cases.
  - **Inconsistent Formatting:** There were several issues with inconsistent data formatting (e.g., different case styles for state names), which required manual cleaning.
  - **Outliers:** States like Puerto Rico and other territories had extremely low income values, which skewed the averages. Handling these outliers could have provided a clearer picture of the U.S. mainland.
  - **Data Completeness:** The dataset didn’t contain income data for all states in all years, so conclusions drawn might not be fully representative.

### Results and Findings
Least 5 States with the Lowest Average Income
From the analysis, the states with the lowest average household income were:

  - **Puerto Rico**
  - **Mississippi**
  - **Arkansas**
  - **West Virginia**
  - **Alabama**

These states have consistently low average income values, which highlights regional economic disparities.
Top 5 States with the Highest Average Income
On the flip side, the states with the highest average household income were:

  - **Colombia**
  - **Connecticut**
  - **New Jersey**
  - **Maryland**
  - **Massachusetts**

These states show the wealthier parts of the U.S. where the household incomes are much higher on average compared to other regions.

### Recommendations
**For Low-Income States:**

- **Invest in Education and Workforce Development**
    Governments in low-income states should prioritize improving education systems, focusing on skills training and vocational education. Higher education access and technical certifications will empower individuals to access higher-       paying jobs. Collaboration between local industries and educational institutions can create training programs tailored to the skills needed in the region, such as tech, healthcare, or manufacturing.

  **Promote Economic Diversification**
    Many low-income states rely on a limited number of industries (like agriculture or resource extraction). Economic diversification can help make states less vulnerable to industry-specific downturns. By incentivizing innovation          hubs, technology startups, and green energy initiatives, governments can help foster new economic sectors that provide better-paying, stable jobs.
    
  **Enhance Infrastructure Investment**
    Improving infrastructure—such as transportation networks, high-speed internet, and public services—can make low-income states more attractive to businesses and entrepreneurs. By connecting rural areas to urban centers and offering      reliable services, states can spur local economic development and increase opportunities for residents.
    
  **Increase Access to Healthcare and Social Services**
    Low-income states often face challenges in healthcare access, which affects workforce productivity. Expanding access to affordable healthcare, mental health services, and social safety nets can lead to a healthier, more productive      workforce, increasing the chances for economic mobility.
    
  **Tax Incentives and Economic Empowerment Zones**
    Offering tax incentives to businesses that move into low-income areas or create jobs in underdeveloped sectors can stimulate economic growth. Government programs like Opportunity Zones (which offer tax breaks to investors in            economically distressed areas) can help attract investment to boost local economies.

**For High-Income States:**

  **Focus on Sustainable Growth**
    High-income states, especially those in regions like Silicon Valley or New York, face growing concerns about housing affordability and income inequality. Governments should focus on policies that promote sustainable growth,             ensuring that the benefits of economic prosperity are more evenly distributed. This could involve developing affordable housing, supporting small businesses, and increasing the minimum wage to reflect the cost of living.
    
  **Encourage Responsible Taxation**
    While high-income states can support strong tax revenues, the government should ensure that tax policies are progressive, ensuring that those who benefit the most contribute fairly. This could include higher taxes on large              corporations or the wealthy, with the revenues reinvested into programs that support lower-income residents and encourage further economic development.
    
  **Invest in Innovation and Technology**
    Maintaining high income levels in these states will require ongoing investments in research and development (R&D). Governments should focus on funding R&D grants and fostering partnerships between universities, private companies,       and the government to maintain their competitive edge in industries like tech, biotechnology, and clean energy.
    
  **Improve Education for Equity**
    Even in high-income states, there are disparities in educational attainment. Government investment in public education, especially in underserved communities, can help reduce inequality. Emphasizing STEM education, higher education     opportunities, and lifelong learning can ensure a future workforce prepared to tackle the challenges of an evolving economy.
    
  **Workforce Development for Emerging Industries**
    High-income states can prepare for future changes by focusing on training programs for industries that are emerging, such as artificial intelligence, green technologies, and healthcare innovation. Tailored workforce development         initiatives will ensure that workers in these states continue to benefit from job opportunities, even as automation and other technological disruptions change the job market.
    
  **Manage Housing and Cost of Living**
    High-income states often face rapidly rising housing costs. Governments can increase affordable housing initiatives, improve zoning laws, and provide incentives for middle-income housing development. Managing the cost of living         will help retain talent and prevent lower-income individuals from being displaced.








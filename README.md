# CLEANING AND EXPLORING USA HOUSEHOLD INCOME
CLEANING AND EXPLORING USA HOUSEHOLD INCOME

### Data Source
The `USHouseholdIncome (1).csv` and `USHouseholdIncome_Statistics (1).csv` were downloaded from Kaggle.com, and both files have been attached within.

### Tools
- Microsoft Excel
- MySQL

### Data Cleaning and Preparation
- After uploading `USHouseholdIncome_Statistics (1).csv`, I realized there was an error in one of the column names.
  
  <p></p>
  <img width="1467" height="582" alt="image" src="https://github.com/user-attachments/assets/d467bf89-611f-4920-bcc6-21f383c6f585" />
  <p></p>
  
- To rename the column `ï»¿id` to `id` in the `us_household_income_statistics` table, I used the following SQL query:

  ```sql
  ALTER TABLE us_project.us_household_income_statistics
  RENAME COLUMN `ï»¿id` TO `id`;

- When I uploaded `USHouseholdIncome (1).csv`, to find duplicate `ids` I used the following query:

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

- After correcting the duplicates, I populated irregular & incosistent entries with query:

  ```sql
  SELECT * FROM us_project.us_household_income
  WHERE LOWER(state_name) = 'alabama';

<p></p>
<img width="1445" height="407" alt="image" src="https://github.com/user-attachments/assets/1716a945-9e19-4452-a600-12bd4a128430" />
<p></p>

- Thereafter, for the analysis not to be skewed, I fetched the 

  


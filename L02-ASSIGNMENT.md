SELECT * FROM JOB_SEARCH JS LIMIT ANY 5;

SELECT * FROM JOB_SEARCH JS;

select column_name, data_type, is_nullable from information_schema."columns" c 
where table_name ='job_search';

ALTER TABLE job_search
ALTER COLUMN "Application Date" TYPE DATE
USING NULLIF(TRIM("Application Date"), '')::DATE,
ALTER COLUMN "Application Deadline" TYPE DATE
USING NULLIF(TRIM("Application Deadline"), '')::DATE;


SELECT DISTINCT "Company"
FROM job_search
ORDER BY "Company" ASC;

I found several cases where same compnay appears with different capitalization, eg zip and Zip. So the unique quantity is not being determined correctly as postgres is treating them as different things.
Two ways to overcome is:
convert everything either to lower or upper and remove unnecassry space using trim().

SELECT DISTINCT LOWER(TRIM("Company")) AS company
FROM job_search
WHERE "Company" IS NOT NULL
ORDER BY company ASC; // to select unique company

select LOWER(TRIM("Company")) as COMPANY_NAME,
COUNT(*) as APPLICATION_COUNT
from job_search js 
where "Company" is not null 
group by LOWER(TRIM("Company"))
order by COMPANY_NAME asc;

SELECT
    MIN("Application Date") AS first_date,
    MAX("Application Date") AS last_date,
    MAX("Application Date") - MIN("Application Date") AS days_between
FROM job_search;

SELECT
    "Application Date" AS application_date,
    COUNT(*) AS application_count
FROM job_search
WHERE "Application Date" IS NOT NULL
GROUP BY "Application Date"
ORDER BY "Application Date" ASC;


SELECT
    dates.application_date,
    COUNT(js."Application Date") AS application_count
FROM generate_series(
    (SELECT MIN("Application Date") FROM job_search),
    (SELECT MAX("Application Date") FROM job_search),
    INTERVAL '1 day'
) AS dates(application_date)
LEFT JOIN job_search js
    ON js."Application Date" = dates.application_date
GROUP BY dates.application_date
ORDER BY dates.application_date ASC;

June 15 – June 21, 2026 is the strongest week
August 3 – August 9, 2026 is the weakest week.
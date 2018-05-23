Welcome to the FSquare wiki!

**Parameters**

* Job Title
* Location
* expected Salary
* skills

**output**
* list of jobs which F1 students are eligible to apply to
  - sorted by the recommendation
  - sorted by the number of skills matched
  - sorted by the salary

**Flow**
1. Input "Job Title" and "Location"
2. Perform web-scraping on job posting websites based on these two inputs
  - determine if the job is eligible for F1 students to apply based on the job description 
  - if so, store this job posting.
3. Show the list of job posting 


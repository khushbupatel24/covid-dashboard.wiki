Welcome to the covid-dashboard wiki!

## Project Description:

Dashboard representing analysed data related to COVID-19 (CANADA) in the form of charts, tables and widgets. This website provides a platform for the victims of any health disease and specialized doctors or any guest users to interact and support each other via social media. Our aim is to promote physical as well as mental health support for people from all over the world as it is difficult for them to go out in such a pandemic situation.  

There will be **3 segments** of the application -

### 1. Frontend -> 

Dashboard in VueJS (https://vuejs.org/), 
Dashboard theme - Bootstrap (https://getbootstrap.com/)
Chart representation - 
ChartJS (https://www.chartjs.org/)  (to represent data in different graph formats),
D3.js (http://d3js.org/)

###  2. Backend (APIs used by the dashboard to fetch and showcase data) -> 
Python - 
Will be used for data analysis and store into database 
Create APIs endpoint for dashboard

DB - MySQL

###  3. Scraper+Scheduler (To fetch data from public APIs) (COVID APIs) ->

Python (Scraper)- scheduler logic is written in Python will fetch data from open APIs and store in JSON format

CronJobs(Scheduler)  - scheduler to fetch the latest data periodically

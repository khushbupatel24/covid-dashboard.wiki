**Description:**

The dashboard is a landing page of the website. It represents the COVID-19 data statistics of different states of CANADA using various graphs.

**Technology:**

Charts and map - Vuejs, Chartjs, bootstrap, Geo-map, axios.

![Dashboard Page](https://github.com/khushbupatel24/covid-dashboard/blob/main/COVID-19-Health-System.png)

[Dashboard Page](http://dashboard.patel422.myweb.cs.uwindsor.ca/#/dashboard)

**Functionality:**

Each chart in the dashboard represents different data such as active cases, total cases, deaths count by states, recovered cases. You can get region wise details of states from the region chart as well. The data shown by the graphs are as per the latest information. 

**How it works:**

Each chart card in the dashboard fetches data using Axios from the backend dynamically. After data fetch, using ChartJS library charts rendered in different cards.

**API to fetch chart data:**

https://api.github.com/repos/khushbupatel24/covid-data/contents/data/recovered.json

**Status-**

**It's complete**. It will only be required to update for some new information. 

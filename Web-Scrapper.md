**Description:**

Web Scrapper fetches the data from open sources. In our project, it fetches the data from open source and stores the latest data into a JSON file. From JSON files, data is provided to charts on the Dashboard page. Maps and Charts are a significant part of our project and are essential to display the latest COVID-19 related statistics of Canada.

**Technology:**

API for Web Scrapper- Python, Pandas ( to filter CSV file data)

**Image:**

For data

![https://github.com/khushbupatel24/covid-dashboard/blob/main/1.jpg](https://github.com/khushbupatel24/covid-dashboard/blob/main/1.jpg)
             
**Functionality:**

The charts and map are displayed on the dashboard.

**How it works:**

* Web scrapper extracts the data from the URL mentioned below-
[https://health-infobase.canada.ca/src/data/covidLive/covid19-download.csv](https://health-infobase.canada.ca/src/data/covidLive/covid19-download.csv)* After fetching the data, the data is filtered with respect to the current date and required columns.
* Next, the data is converted into JSON format.
* Finally uploaded on the repository (URL given beneath)
[https://api.github.com/repos/khushbupatel24/covid-data/contents/data](https://api.github.com/repos/khushbupatel24/covid-data/contents/data)

**Status:**

**It's complete.** It will only be required to update for some new information.

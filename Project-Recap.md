# Project 3 Recap: Team We are Team Will Work for Food

## Approach

* We wanted to build a job search platform with an interactive map, since so many of the people in our class are currently job hunting. The purpose of our map is to show, with each data job search (i.e. "Data Analyst", "Data Scientist", "Statistician", etc), we will show the top 15 cities with current job listings for those positions. 
* To make the project a little easier on us, we decided to limit the number of cities to 24. We combined two lists that we found on CNBC, one of where Millennials and GenXer's are relocating to most. 
* We wanted to create an interactive map that used real-time search results from an API to tell which of these cities were the most in need of the specific job you’re looking for, whether it be data analyst, scientist, etc.
* However, we could not find a usable or reliable API for a job search so we did a web scrapping of Career Builder. We also wanted to integrate elements that we thought were important to a job search, such as the prosperity of the state, the median income per household, housing prices and average salary per job title per city, all which we all obtained from either an existing data set or a web scrape. 
* Our landing page looks like a regular job search engine. However, when you choose the specific data job you are looking for, you're redirected to a dashboard with a map and graph visuals. 
* The markers on our map show the number of current listings in that city and the average income per job title for that city. On the right of the map, a static graph shows the median housing prices for each city. Below, a state ranking scorecard populates based on the city marker that you click on. 

## Coding


Project Overview: 

This project leverages Python to simplify the process of finding housing options that best suit individual preferences. 
The primary objectives are to build a comprehensive dataset of apartment complexes in Davis, analyze the key factors that influence housing decisions, and visualize how these factors interact. 
Using the Google Maps API, this project collects information for 60 apartment complexes across the city, including location, transit time to campus, and Google ratings. 
Python tools are used to scrape, clean, and analyze the data, while visualizations such as word clouds and interactive maps help illustrate trends in student reviews and spatial distribution. 
The analysis reveals meaningful relationships among distance, commute time, and apartment quality, underscoring the value of data-driven insights for students navigating the most stressful annual decision: choosing where to live.

Tools Used

- Python (pandas, numpy, requests, BeautifulSoup, folium, wordcloud packages)
- Google Maps Places API
- Jupyter Notebook
- VS Code

Files:

- sta141b_final_project.ipynb - complete code appendix, compiled in Visual Studio Code, Jupyter notebook format 
- ucd_apartments_text_search.csv - first attempt on Google Maps' API scraping. Has 60 rows of apartment complexes' information
- ucd_apartments_with_everything.csv - complete dataset as in a data frame, scraped and added apartment's walking/cycling/transit (Taking the Bus) time, distance to UC Davis Silo Terminal (UC Davis Central Area) variables for distance versus rating analysis
- ucd_apartments_with_everything_south_cluster_rating<3.csv - a sliced version of data frame from "ucd_apartments_with_everything.csv". Only has 3 rows of apartment information that are clustered in the Southern Davis area and are all rated below 3-stars.
- map.html - an interactive map feature where one can select the ratings as subgroups to view the distribution of apartment housing in tiers list, and click on pop-ups to view a detailed description of a specific apartment complex

Data Sources Used:

- Google Maps Places API
- UC Davis Unitrans routes
- Yelp (initial tests)
- CollegePads (initial tests)

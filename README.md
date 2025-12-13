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
  
    - Dataset Variable Descriptions:
      “place_id”: A unique identifier assigned by the Google Places API for each apartment complex.
      “name”: The name of the apartment complex.
      “address”: The full formatted street address of the apartment.
      “lat”: The latitude coordinate of the apartment’s location.
      “lng”: The longitude coordinate of the apartment’s location.
      “rating”: The average Google rating (on a 0–5 scale) for the apartment.
      “user_ratings_total”: The total number of Google reviews contributing to the rating.
      “types”: The category labels assigned by the Google Places API (e.g., “apartment_complex”, “establishment”).
      “walk_time_sec_to_silo”: Estimated walking time to the UC Davis Silo, measured in seconds.
      “walk_time_text_to_silo”: Human-readable walking duration (e.g., “20 mins”).
      “walk_distance_m_to_silo”: Estimated walking distance to the Silo in meters.
      “cycling_time_sec_to_silo”: Estimated cycling time to the Silo in seconds.
      “cycling_time_text_to_silo”: Human-readable cycling duration (e.g., “6 mins”).
      “cycling_distance_m_to_silo”: Estimated cycling distance to the Silo in meters.
      “transit_time_sec_to_silo”: Estimated public transit travel time to the Silo in seconds.
      “transit_time_text_to_silo”: Human-readable transit duration (e.g., “22 mins”).
      “transit_distance_m_to_silo”: Estimated travel distance using transit, measured in meters.

- ucd_apartments_with_everything_south_cluster_rating<3.csv - a sliced version of data frame from "ucd_apartments_with_everything.csv". Only has 3 rows of apartment information that are clustered in the Southern Davis area and are all rated below 3-stars.
- map.html - an interactive map feature where one can select the ratings as subgroups to view the distribution of apartment housing in tiers list, and click on pop-ups to view a detailed description of a specific apartment complex
- STA141B_Final_Project.pdf - the complete final project report, with abstract, introduction, methods, results, summary, references, lists of tables and plots, and code appendix.

Data Sources Used:

- Google Maps Places API
  - To successfully run the code, you need your own Google Maps API, which can be requested from https://console.cloud.google.com/apis/credentials. 
- UC Davis Unitrans routes
- Yelp (initial tests)
- CollegePads (initial tests)


Conclusion and Results:

Overall, this project proves that proximity to UC Davis does not play a significant role in apartment ratings. We showed that more qualitative factors, like a reliable maintenance staff, responsiveness, and overall condition, are what matter most in determining overall satisfaction. In other words, our project proposed a better understanding of the apartment sourcing for students in the intense housing market of Davis.

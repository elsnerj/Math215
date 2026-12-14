# Josie Elsner Math215 Final Project

# Final Project Investigating Global Street Food 

### Street Food Background
Have you ever walked around a city and seen stalls and kiosks of people preparing and selling food? This is street food. Street food is generally ready to eat food or beverages prepared or sold on the street or in other similarly public places. Often this food is a traditional item to the area in which it is made and sold. Therefore, street food is a great look into the local culture of a country. To learn more about the significance of street food visit: https://pmc.ncbi.nlm.nih.gov/articles/PMC7916948/.

### Project Data Source
In this project, I am exploring a dataset of street food from 11 different countries. This data was collected by Hamidreza Naderbeygi to to explore global culinary diversity, model regional food trends, or build recommendation engines. This data includes columns of data on the dish name, the country or origin, the city of origin, the ingredients, the preparation method, a description of the dish, the typical price in US dollars, and if the dish is vegetarian or not. 

Link to data:  https://www.kaggle.com/datasets/benjnb/global-street-food-dataset/data

### Are vegetarian street food dishes less expensive than non-vegetarian dishes?
One of the benefits of eating street food that it is usually less expensive than eating at restaurants. I wanted to see if you wanted to save money if you should go for vegetarian options. Because meat is generally expensive and requires additional considerations and preparation for street vendors, I would assume that it would be more expensive to have a non-vegetarian dish.

To investigate this, I first got rid of the duplicate rows of data in my dataset. I then I sorted the data on the dishes by if it was vegetarian or not. I then found the mean price for the dishes that were vegetarian and non-vegetarian. 
<img src="images/violin_plot_1.png"  width="800">

This is the  distribution of prices for the vegetarian and non-vegetarian dishes with the means denoted on the plot. The mean price of the non-vegetarian dish was higher than the vegetarian dishes; however, the larger range of data makes determining if these values are actually significantly different requires the use of statistics. 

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

This is the  distribution of prices for the vegetarian and non-vegetarian dishes with the means denoted on the plot. The mean price of the non-vegetarian dish ($2.99) was higher than the vegetarian dishes ($2.64). However, the larger range of prices for the non-vegetarian dishes makes determining if these values are actually significantly different requires the use of statistics. 

The test I used to determine this is called the Mann-Whitney U Test, and it essentially determines if one distribution of data is higher than the other. From this test, I found that there is actually no significant difference between price and if the dish is vegetarian. So even though the non-vegetarian dishes have a slightly larger mean (35 cents more), it is not significant enough to make a concrete conclusion. This was a surprising finding!

### What is the most common preparation method and how does that change by country?
After looking at the prices of dishes with and without meat, I then wanted to look at how dishes are prepared. The dataset I used had the preparation method as a column. This allowed me to easily find the most common preparation method by sorting the data by the method and counting the occurrences. I found that the most common preparation method is grilling followed by frying. 

I then wanted to see how this method changed by country, because that could give a good insight into how the different cultures of countries affect how street food is prepared. To find this, I did a crosstab analysis of the countries and the cooking methods. This gave the percent of dishes prepared by each method for each country. 
<img src="images/box_plot.png"  width="800">

This graph makes it very obvious which methods are used the most in each country. This chart is also very good for seeing the variation in the countries by noticing the different make ups of each bar. For example South Africa is the only country to use the Stewed method. Egypt is the only country that uses the boiling method. We can also see the large amount of countries that grill their street food dishes where 7 out of the 11 countries use that method. The next most common method is fried where 4 out of 11 countries use that method. It can also be determined that Japan uses the most variety of methods in street food as it uses 4 different methods.

### Which countries are similar based on price, method of preparation, and vegetarianism? 
After looking at the similarities and differences of street food preparation based on the country I wanted to make groups of countries with similar street food based on the price, method, and use of meat or not. To do this I first had to reconfigure the data sets to show have the percent of dishes with each preparation method, the percent of vegetarian dishes, and the average price for each country. Then the data had to be normalized, so the columns of data would be on the same scale as each other. After that, I performed a hierarchical clustering analysis. This is a machine learning method that groups similar data points into a tree diagram called a dendrogram. 
<img src="images/dendogram.png"  width="800">

The red line in the graph is where I made my clusters. That means that I have found three pairs of countries that are similar based on these characteristics. I then can add this cluster label to the data so I can tell which counties are paired up. I then graphed the the clusters based on the cluster they are in.

<img src = "images/map_cluster.png" width= "1000">

From this graph it is clear that the coral colored cluster (India and Thailand) are close together geographically. We also have Turkey and Lebanon (dark blue) in cluster 3 which are adjacent countries. Cluster 2 (mint green), with the USA and Nigeria, however is not geographically close together. I would expect that countries geographically near each other would be more similar, and therefore in the same cluster. This not always true. We can see the US and Mexico are in different clusters and Egypt and Israel are in different clusters even though they are adjacent countries.


### Which countries use similar ingredients in their street food dishes?
After looking at the similarities between price, preparation method, and vegetarianism and getting unexpected results I then looked at the ingredients. To find the similarities between ingredients I first needed to get all of the ingredients for each country into a list of strings. I then used a method called Similarity Matrix from Multi-Label Data which would give me the similarity of each country's ingredients to every other countries ingredients. It does this by creating a binary matrix which says if a certain string is in a list or not. Then I created a similarity matrix which uses the cosine similarity method to give the similarities between lists. I then made this into a heatmap.
<img src = "images/heatmap.png" width = "1000">

From the heat map, we can see that the similarity is not super strong. The strongest similarity is between Israel and India followed closely by Nigeria  and Israel. I think that this analysis is is limited by some countries like Nigeria , South Africa, Egypt, and Israel all have way less ingredients than the other countries because they only have one dish in the dataset. In addition, some of the ingredients are put in differently even though they are similar, but I don't know how to fix that. Despite  these limitations, this is still interesting to look at and compare to the clustering. Many countries in the same cluster are not similar based on ingredients.

### Conclusions
**Street food price does not depend on if the dish is vegetarian or not.** Even though the mean of non-vegetarian meal was higher, the statistics test I did showed it was not significant.

**The most common preparation method of street food is grilling.** This is shown my a majority of countries having this as a main method of preparation. 

**Similarities in price, preparation method, and vegetarianism is not geographically dependent.** This was seen by clusters not being formed near geographic locations.

**Similarities in ingredients is not super strong and differ from the previous clustering.** The most similar countries in terms of ingredients was Israel and India which are not in a cluster together and are not geologically close either.

If I had more time I would like to find another similar dataset that included more countries. I also would like to do a better geographical analysis and ingredient comparision by making similar ingredients equivilant.

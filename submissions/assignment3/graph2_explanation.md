  This file explains the choices behind Graph 2: Delays on Toronto Subways by Line and Day of the Week 
 
    -- About the data
    I used the data on Toronto Transit Commission (TTC) subway delays, available through the Toronto Open Data Portal (https://open.toronto.ca/dataset/ttc-subway-delay-data/).
    The dataset contains each instance of a delay on the TTC subways in 2024. It includes a timestamp, station, line, cause of delay, and length of delay. 
    I chose this dataset because it allows for many visualizations. It is also relateable and easily interpretable. 
  

    > What software did you use to create your data visualization?
    I created this visual in Excel. An excel sheet is included in the submission. The data wrangling was done in Python using pandas. 

    > Who is your intended audience? 
    The intended audience is the general public of Toronto.

    > What information or message are you trying to convey with your visualization? 
    In this visualization I wanted to explore another aspect of the reliability of the TTC system. This time I take the view of comparing the length of delays on each line by the day of the week. 
    I choose this approach because there is a clear interpretation: there are more delays during the workweek. This is an important distinction because delays that happen during the work-week are more costly to the commuters and to the general public. 


    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    I used a stacked bar chart because it allows me to combine the day dimension (x-axis) with the Line dimension (stacked segments). In this case, I focus only on the length of the delay rather than the number of delays.
    I believe that this is a stronger argument because it is more interpretable.

    Furthermore, I only used the number of hours delayed annually rather than the proportion (ie. the segments don't sum to 100). In this graph the main idea was to highlight the magnitude of the issue (by day of week), with some comparison of the lines. By contrast, the primary objective of Graph 1 was trying to compare the lines.
    
    On the visual elements, the chart is paired back. It uses the colors of the TTC lines to help with readability. The axes are labeled and the legend includes the name and number of the line. 

    
    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    This graph is only partially reproducible. I prepare the data in python (code supplied). This yields the dataframe with which the graph was made. Since the bar graph was made in Excel, there is no direct reproducibility. 
    This is a drawback of using Excel (or PowerBI, tableau etc.), especially if the plot needs to be regularly updated. The use for this graph would be in a report or news article. 
    It would not be the best choice for an operations perspective. In other words, the TTC should use reproducible graphs to track their performance!

    
    > How did you ensure that your data visualization is accessible?  
    The visual is paired back. It uses the same colors as the TTC, which makes is easier to read. The labels are sufficiently large and legible.


    > Who are the individuals and communities who might be impacted by your visualization?  
    As with Graph 1, the individuals that are directly impacted are the TTC riders. However, the broader community - local and provincial governments, drivers, business owners - are indirectly impacted through political action, traffic, availability of customers and workers. 
    
    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 
    For this visual I focused on the length of delays, subway line, and day of the week. This captured the message of reliability of the commute by highlighting the magnitude of the delays. 
    I chose to exclude the number of delays, the stations, and the causes. These aspects were not critical to the message and would add clutter to the graphic. For example, there are too many stations to stack them all in a chart. 
    The causes of the dealys are an interesting next step, but I deemed them beyond the scope of this graphic.
    
    > What ‘underwater labour’ contributed to your final data visualization product?

    The additional work was finding the data, preprocessing it, trying different types of visuals. 
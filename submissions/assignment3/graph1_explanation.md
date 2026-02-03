  This file explains the choices behind Graph 1: Delays on Toronto Subways by Line (2024)
  

    -- About the data
    I used the data on Toronto Transit Commission (TTC) subway delays, available through the Toronto Open Data Portal (https://open.toronto.ca/dataset/ttc-subway-delay-data/).
    The dataset contains each instance of a delay on the TTC subways in 2024. It includes a timestamp, station, line, cause of delay, and length of delay. 
    I chose this dataset because it allows for many visualizations. It is also relateable and easily interpretable. 
  
  
    -- What software did you use to create your data visualization?
    I created this visualization in Python using the matplotlib packages. Initial data wrangling is done also in python, using pandas.

    > Who is your intended audience? 
    The intended audience is the general public of Toronto. 

    > What information or message are you trying to convey with your visualization? 
    The TTC operates one of the primary transportation networks in the GTA, Canada's most populated urban area. As such, delays are very impactful to the quality of life and productivity of the city. 
    The intent of this graph is to highlight that (1) the backbone of the network (its subways) is under strain and (2) identify which of the subway lines are most affected by delays. 


    > What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots? 
    
    I wanted to consider the different lines, because in Toronto everyone has an opinion on the worst subway line. Unsuprisingly, everyone thinks that their commute is the worst. 
    I bring some data to showcase one aspect of the commute: its reliability. I do this using two metrics: the number of delays and the total length of the delays for the whole year. 
    These are measures of the extensive and intensive margins of (lack of) reliability.
    
    By using a donut (pie) chart, I can directly compare what share of the delays affect Line 1 versus 2. Futhermore, I include the count of the delays and the number of hours delayed, respectively. 
    This allows the audience to gauge the magnitude of the problem. Hours delayed on the subway is particularly strong because it's easily interpretable. For example, over 2024, the Yonge-University line was delayed a cumulative 706 hours. 
    That amounts to over 17 weeks of full-time work; not to mention that each delay affects thousands of riders.

    On the visual decisions, I deliberately matched the colors of the TTC lines. This makes the chart much easier to read, as the target audience is used to associating line 1 with yellow, etc. 
    Lastly, I initially made a regular pie chart with the same information. Purely for esthetic reasons, I switched it to a donut chart. It is identical but the 'donut hole' in the middle makes it look more modern.

    > How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization? 
    The full code is supplied. This includes initial formatting and two versions of the plot (pie and donut versions). To reproduce the charts, one only needs to download the data. A link is provided.


    > How did you ensure that your data visualization is accessible?  
    I use the same color scheme as the TTC (green, yellow, purple). This makes it easy to read for an audience that is familiar with the context. Labels are relatively large and comprehensive, without becoming obtrusive. For example, I use all three ways of distinguishing the lines (name, color, number).


    > Who are the individuals and communities who might be impacted by your visualization?  
    The main group of impacted individuals are the TTC riders. In addition, other stakeholders are indirectly affected including: the TTC agency, local and provincial government, drivers, business owners. 
    Since the TTC is such an integral part of the operation of Toronto and the GTA, its reliability has far reaching effects.

    > How did you choose which features of your chosen dataset to include or exclude from your visualization? 

    I chose to focus on the delays by line using two metrics (number and length of delays). These were the two most salient features in the data to the question of reliability. 
    For example, I chose to omit the stations and the causes of the delays. These two perspectives are important to a full discussion but are too detailed for the main graphic. 
    I wanted to highlight the magnitude of the problem, rather than whether the delay is because of mechanical failure or weather. Similarly, I used Lines as the level of observation because there are too many stations to put on a graphic. 

    
    > What ‘underwater labour’ contributed to your final data visualization product?

    Some of the not visible work is the initial choice of what question to tackle, finding the dataset, the datawrangling, and about 4 other versions of the plot before reaching this one. 
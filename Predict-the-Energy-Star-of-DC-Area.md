Problem Definition  

we will work with [public available building energy data](http://opendata.dc.gov/) from Washington D.C.
We want to use the energy data to building and interpret the results to find the factors which influence the score.  
It is a Supervised and Regression task.  
  
  
  
  
1. Data cleaning and formatting    
  [image1]  
We got an data which contains 37 columns.  The first thing is we need to know what all the column names meant.  
So I look at this File. [DC Energy Benchmarking Data Glossary](https://doee.dc.gov/sites/default/files/dc/sites/ddoe/publication/attachments/Data%20Glossary%20for%20Energy%20and%20Water%20Performance%20Benchmarking%20Data%20Results_3.pdf)  
  
Missing Data and Outliers   
Here we need to deal with the Missing Data and Outliers.  
It is totally depends upon the importance of the variable. 
 


---  


2. Exploratory data analysis .   
Why the it has many negative value in the image.  
Kenel Density Estimation
Foundation:  
what is a Kernel.  



why so many buildings have very high and very low scores which we could by selecting these buildings and seeing what they have in common. (a better method of scoring buildings) 


[Pearson correlation coefficient](https://www.statisticshowto.datasciencecentral.com/probability-and-statistics/correlation-coefficient-formula/)

---

3. Feature engineering and selection
4. Compare several machine learning models on a performance metric
5. Perform hyperparameter tuning on the best model
6. Evaluate the best model on the testing set
7. Interpret the model results
8. Draw conclusions and document work
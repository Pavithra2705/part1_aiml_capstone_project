# Part 1 — Data Cleaning and EDA (Bike Sharing Dataset)

## About the dataset

I used the UCI Bike Sharing Dataset (day.csv). It has daily bike rental data for 731 days, covering 2011 and 2012. It has 16 columns like season, weather, temperature, humidity, windspeed, and cnt, which is the total number of bikes rented that day. cnt is just casual plus registered added together.

I picked this dataset because it has a good mix of numeric and categorical data, so I could show all the EDA steps properly.

## Step 1: Loading the data

Loaded it with pd.read_csv. Printed the first five rows, the column types, and the shape.

Shape came out to 731 rows and 16 columns. All columns were numeric except dteday, which was stored as text instead of a proper date.

## Step 2: Missing values

Checked missing values using isnull().sum() and converted it to percentage. Every column came back with 0 missing values, so nothing crossed the 20% mark.

Since nothing was missing, the median-fill code doesn't change any data here, but I kept it in the notebook since the pipeline should still work if a future dataset does have gaps.

I chose median over mean because mean gets pulled around by extreme values, while median just picks the middle value and stays stable even if a few days have unusually high numbers.

## Step 3: Duplicate rows

Checked with duplicated().sum(). Got 0 duplicate rows, so nothing was removed, and the missing value percentage stayed the same before and after.

## Step 4: Fixing data types

dteday was stored as text, so I converted it to a proper date using pd.to_datetime. Season was stored as plain numbers (1 to 4), so I mapped it to actual words like Spring, Summer, Fall, Winter and converted that to category type. I also converted yr, mnth, holiday, weekday, workingday and weathersit to category type since they are repeating codes and not real numeric values.

Memory usage before conversion was 130981 bytes. After conversion it dropped to 59341 bytes, saving about 71640 bytes, roughly 55% less.

## Step 5: Descriptive stats and skewness

Ran describe() on the numeric columns and checked skew for each one. Windspeed came out at 0.677 and casual came out at 1.266, both positively skewed. The rest were close to zero.

Casual was the most skewed column. This means most days have a normal number of casual riders, but a few days have very high numbers, and that pulls the average up. If I filled missing values in this column using the mean, it would give a number higher than what a normal day looks like, so median is the safer choice.

## Step 6: Outlier check

Used the IQR method on temp and cnt. Both columns came back with 0 outliers, so nothing needed capping or removing. I'm keeping both columns as they are for Part 2.

## Step 7: Visualizations

Line plot shows cnt over time. Demand is clearly higher in 2012 than 2011, and there is a seasonal pattern, low in winter and high in summer and fall.

Bar chart shows season versus average demand. Fall has the highest average and Spring has the lowest.

Histogram of casual shows most values bunched on the low side with a long tail going right, matching the skew number from before.

Scatter plot of temp versus cnt shows a clear positive relationship. As temperature goes up, rentals tend to go up too, though it flattens out a bit at very high temperatures.

Box plot of weathersit versus cnt shows clear weather days have the highest median and widest spread. As weather gets worse, both median and spread drop.

## Step 8: Correlation heatmap

Built the correlation matrix and plotted it as a heatmap. The highest correlated pair was temp and atemp at 0.99. This isn't a real insight though, since atemp is just the feels-like version of temp, so they are almost measuring the same thing twice, not two separate things influencing each other.

Registered and cnt also came out high at 0.95, but that is expected since cnt is literally casual plus registered.

## Step 9: Mean vs median for the two most skewed columns

Top two skewed columns were casual and windspeed. Casual had a mean of 848.18 and a median of 713.00. Windspeed had a mean of 0.1905 and a median of 0.1810.

Both are skewed positively, so mean sits above median in both cases. If either had missing values, I would fill using median for the same reason as before. Checked isnull().sum() on both columns after and confirmed 0 nulls remain.

## Step 10: Spearman vs Pearson correlation

Computed both Pearson and Spearman correlation matrices and found the three pairs with the biggest gap between them. Casual and registered, temp and casual, and atemp and casual all showed Spearman higher than Pearson by around 0.12 to 0.13.

This means these relationships move together consistently but not in a straight line, more like a curve. For Part 2, I will lean on Spearman for anything involving casual, since it captures this pattern better than Pearson.

## Step 11: Grouped aggregation

Grouped by season and looked at mean, std and count of cnt. Fall had the highest mean at 5644.30, Spring had the lowest at 2604.13, and Winter had the highest standard deviation at 1699.62.

Winter having a high spread but a lower mean than Fall or Summer means winter demand is inconsistent, some winter days rent close to summer levels, others are very low. So season alone isn't enough to predict a winter day accurately.

The ratio between highest and lowest mean came out to 2.17, meaning Fall gets more than double the rentals of Spring on average. That's a big enough gap to say season does carry some predictive signal, just not a very precise one.

## Files in this repo

day.csv is the raw dataset. part1.ipynb has all the cleaning, EDA and visualization code. cleaned_data.csv is the cleaned dataset saved at the end, used in Part 2 and Part 3. The plot images are saved as lineplot.png, barplot.png, histplot.png, scatterplot.png, boxplot.png and heatmap.png. This file is the README.

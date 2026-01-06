This page will help you take your first steps with the project.

## Step 1: Download the data
To begin, we’ve shared some sample weeks of data so you can explore before moving on to the full dataset.
* 🔗 [Download sample of first week of data (.csv)](https://github.com/supersensetech/maths-challenge/blob/main/Data/power_per_hour_20250724_20250730_sum.csv)
* 🔗 [Download sample of second week of data (.csv)](https://github.com/supersensetech/maths-challenge/blob/main/Data/power_per_hour_20250731_20250806_sum.csv)

## Step 2: Open the file 
You can open the data in Excel, Python, or another language you prefer.

In Excel, you can use built-in functions like `=AVERAGE()`, `=MEDIAN()`, `=MODE()`, and `=STDEV()` to calculate key statistics.

In Python, you can use libraries like pandas to load and analyse the data:

```
import pandas as pd
df = pd.read_csv("power_per_hour_20250731_20250806_sum.csv")
df.describe()
```

## Step 3: Explore the basics
Start by getting to know the data:
* What is the mean level of activity across the week?
* What are the median and mode?
* How much does activity vary — what is the range or standard deviation?

Then look at how activity changes through time.
What does a **typical day** look like? When are the busiest and quietest hours? Try calculating the average activity for each hour and plotting it on a chart to show the rhythm of a day.

As you work, watch for gaps, zeros, or unusual spikes — what might they represent, and how will you handle them?

Finish by summarising what you’ve found. What do you notice about daily rhythms? Do weekends look different from weekdays?

This short exercise will help you practise cleaning data, calculating basic statistics, and turning numbers into insight, preparing you for the full dataset.


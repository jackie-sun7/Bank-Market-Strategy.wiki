![JOB](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/internet%20image.png)
<br>(image from the website: https://www.neuraldesigner.com/learning/examples/bank-marketing-campaign)
<br><br>Phone calls are one of the most comment bank marketing strategy. The marketing department makes hundreds of calls every single day, but every call has its cost. Therefore, call the right people at right time will increase the response rate and help the bank decrease the marking expense. To find the 'right people' and 'right time', we explore the dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing#) to answer three questions below.
  1.  **What kind of people are more intended to become our customer?**
  2.  **Does it worth spending a long time talking with the same people?**
  3.  **At which time slot, will marketing calls have a higher success rate?**

Before answer these questions, we need to take a look at our dataset to know what information we obtain.

    df = pd.read_csv('bank-additional-full.csv', sep=';')
    df.shape #(41188, 21)

From above, we know the shape of the dataset, and detailed descriptions are in [Data Info Page](https://github.com/jackie-sun7/Bank-Market-Strategy/wiki/Data-Info). This information can be set into 4 categories: personal, last contact, and economic attributes. Personal information helps us find the target group in question 1, the last contact helps to find the correlation in question 2, and economic attributes will give a clue to question 3 for the time period.

# Step 1: Data Wrangling

## Data Engineering
### Personal Info
Attributes for personal info includes ['age', 'job', 'marital', 'education', 'default', 'housing', 'loan']. Since only 'age' is numeric value, we can allocate it to bins by quntails.


### Contact Info
we pick 3 meaningful variables to analyze the relationship between contact length/time and success rate. Since there are few sample in large number group in 'previous' and 'campaign', so we merge them as '1+' and '5+'.


### Time and economic Info

For 'month' and 'day_of_week', we transfer the character to the integer, which is easier to sort. For other numerical economic variables, we cut them into bins by quintiles.  


# Step 2: Exploratory Data Analysis
## 1.What kind of people are more intended to become our customers?
The following chart helps us understand the response rate in demographic buckets. The higher the response rate, the more possibility of obtaining successful campaigns.
In the following charts, the orange scatters line shows the response rate in each bucket and the grey bar shows the population in the bucket. The reason for drawing a histogram is to avoid biased response rate in a small sample size. Therefore, **our target buckets are the group with a high response rate and comparable-size samples**.

<br>**Age: Higher response rate in young and elder group.**<br>
![AGE](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/age.png)
<br><br>**Job: Higher response rate in retire and student group.**<br>
![JOB](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/job.png)
<br><br>**Education: Higher response rate in university degree group.** (Illiterate group has a sample size, so we will ignore it.) <br>
![EDU](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/education.png)
<br><br>**Marriage: Higher response rate in single group.**<br>
![MAR](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/marital.png)
<br><br>**Loan: Higher response rate in people with loan histiory.**<br>
![HOU](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/housing.png)
![LOAN](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/loan.png)

  According to the charts above,  we can find the clue of what kind of people are more intended to become our customer after a phone campaign: **Student and retire people**

## 2.Does it worth spending a long time talking with the same people?
  The following chart helps us understand the response rate in different call duration and campaign times. 

<br>**Duration: Higher response rate in longer duration.**<br>
![DUR](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/duration.png)
<br><br>**Campaign times: Lower response rate in multiple campaign group.**<br>
![CAM](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/campaign.png)

  According to the charts above, we can find the clue of whether it worth spending a long time talking with the same people. The answer is yes if just in one call, but no if try multiple times.

## 3.At which time slot, will marketing calls have a higher success rate?
  The following chart helps us understand the response rate day of weeks and consumer price index. 
<br>**Day of Week: Monday and Friday have lower response rate.**<br>
![DAY](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/day_of_week.png)
<br><br>**Consumer Price Index: Lower response rate in high CPI but increase after a threshold.** At low CPI, people may be inclined to deposit instead of investing; but at very high CPI, people earn more money so saving more.<br>
![CPI](https://github.com/jackie-sun7/Bank-Market-Strategy/blob/master/output/cpi.png)

  According to the charts above, we can find the clue of when will marketing calls have a higher success rate. Tuesday, Wednesday and Thursday is a good time to make a marketing campaign. Deep bullish or bearish markets are great chances for opening new accounts.

# Conclusion 

We can find in the EDA result
 - Juniors and elders are more inclined to accept market campaigns. 
 - Long contact duration and low frequency is a strategy to gain customers. 
 - Extreme economic condition is a great marketing opportunity. 
<br><br>Most importantly, have a rest on Monday and Friday. :)

<br>github page: https://github.com/jackie-sun7/Bank-Market-Strategy
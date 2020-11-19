Phone calls are one of the most comment bank marketing strategy. The marketing department makes hundreds of calls every single day, but every call has its cost. Therefore, call the right people at right time will increase the response rate and help the bank decrease the marking expense. To find the 'right people' and 'right time', we explore the dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing#) to answer three questions below.
  1.  **Does it worth spending a long time talking with the same people?**
  2.  **What kind of people are more intended to become our customer.**
  3.  **At which time slot, will marketing calls have a higher success rate?**

Before answer these questions, we need to take a look at our dataset to know what information we obtain.

    df = pd.read_csv('bank-additional-full.csv', sep=';')
    df.shape #(41188, 21)

From above, we know the shape of the dataset, and detailed descriptions are in [Data Info Page](https://github.com/jackie-sun7/Bank-Market-Strategy/wiki/Data-Info). This information can be set into 4 categories: personal, last contact, and economic attributes. Personal information helps us find the target group in question 2, the last contact helps to find the correlation in question 1, and economic attributes will give a clue to question 3 for the time period.

# Step 1: Data Wrangling

    # set target to bool value
    df['y_bool'] = np.where(df['y']=='yes', 1, 0)
    df = df.drop(['y'], axis=1)

    #train test split to avoid information leakage
    features = [col for col in df.columns if col != 'y_bool']
    X_train, X_test, y_train, y_test = train_test_split(df[features], df['y_bool'], test_size=0.33, random_state=42)

    X_train.isna().sum().sum() #0

Our target value is categorical, so we use np.where to transfer it to bool value 0,1. Then to avoid information leakage, we need to do train-test-split and only process Exploratory data analysis on the train set, so we can find we do not have missing value in the dataset.

## Data Engineering(take personal information as an example)

Attributes for personal info includes ['age', 'job', 'marital', 'education', 'default', 'housing', 'loan']. Since only 'age' is numeric value, we can allocate it to bins by quntails.

    pd.qcut(X_train['age'], q=5)

`Return: Name: age, Length: 27595, dtype: category
Categories (5, interval[float64]): [(16.999, 31.0] < (31.0, 35.0] < (35.0, 41.0] < (41.0, 49.0] < (49.0, 98.0]]`

Although qcut set into equally weighted bins, but the dividing point is not meaningful, so we manually adjust the bins to (0,30), (30,35), (35, 40), (40, 50), (50,100) as below.

    X_train_personal = X_train[['job', 'marital', 'education', 'default', 'housing', 'loan']].copy()
    X_train_personal['age'] = pd.cut(X_train['age'],bins=(0, 30, 35, 40, 45, 50, 100))

Next, use OneHotEncoder to create a sparse date set.

    enc = OneHotEncoder(handle_unknown='ignore')
    X_train_personal_encode = enc.fit_transform(X_train_personal)

# Step 2: Exploratory Data Analysis
The following chart helps us understand the response rate in demographic buckets. The Orange scatter line shows the response rate in each bucket and the grey bar shows the population in the bucket. The reason for drawing a histogram is to avoid biased response rate in a small sample size.

<br><br>**Age: Higher response rate in young and elder group.**<br>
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



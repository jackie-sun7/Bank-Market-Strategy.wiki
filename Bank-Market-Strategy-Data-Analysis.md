Phone calls are one of the most comment bank marketing strategy. The marketing department makes hundreds of calls every single day, but every call has its cost. Therefore, call the right people at right time will increase the response rate and help the bank decrease the marking expense. To find the 'right people' and 'right time', we explore the dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing#) to answer three questions below.
  1.  **When people answer the marketing call, is the longer the call, the higer posibility he or she will subscribs a term deposit?**
  2.  **What kind of people are more inclended to become our customer.**
  3.  **At which time slot, will marketing call have higher success rate?**

|  Data   | Definition  |Detail|
|  ----  | ----------  |---- |
| AGE  | (numeric) ||
| JOB  | (categorical) | 'admin.', 'blue-collar', 'entrepreneur',<br> 'housemaid', 'management', 'retired',<br> 'self-employed', 'services', 'student',<br> 'technician', 'unemployed', 'unknown'|
| MARITAL  | marital status (categorical) |'divorced', 'married', 'single','unknown'|
| EDUCATION  |(categorical)|'basic.4y','basic.6y','basic.9y',<br>'high.school','illiterate','professional.course',<br>'university.degree','unknown'|
| DEFAULT  | has credit in default? (categorical) |'no','yes','unknown'|
| HOUSING  | has housing loan? (categorical) |'no','yes','unknown'|
| LOAN  | has personal loan? (categorical) |'no','yes','unknown'|
| CONTACT  | contact communication type (categorical) |'cellular','telephone'|
| MONTH  | last contact month of year (categorical) |'jan', 'feb', 'mar', ..., 'nov', 'dec'|
| DAY_OF_WEEK  | last contact day of the week (categorical) |'mon','tue','wed','thu','fri'|
| DURATION  | last contact duration, in seconds (numeric) |if duration=0 then y='no'|
| CAMPAIGN  | number of contacts performed during this campaign (numeric)  |includes last contact)|
| PDAYS  | number of days that passed by after the client was last contacted from a previous campaign (numeric) |999 means client was not previously contacted|
| PREVIOUS  | number of contacts performed before this campaign (numeric) ||
| POUTCOME  | outcome of the previous marketing campaign (categorical) |'failure','nonexistent','success'|
| EMP.VAR.RATE  | employment variation rate (numeric) |quarterly indicator |
| CONS.PRICE.IDX  | consumer price index (numeric) |monthly indicator|
| CONS.CONF.IDX  | consumer confidence index (numeric) |monthly indicator|
| EURIBOR3M  | euribor 3 month rate (numeric) |daily indicator|
| NR.EMPLOYED  | number of employees (numeric) |quarterly indicator|
| Y  | has the client subscribed a term deposit? (binary) |'yes','no'|



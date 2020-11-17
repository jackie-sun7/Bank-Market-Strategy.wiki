Phone calls are one of the most comment bank marketing strategy. The marketing department makes hundreds of calls every single day, but every call has its cost. Therefore, call the right people at right time will increase the response rate and help the bank decrease the marking expense. To find the 'right people' and 'right time', we explore the dataset from [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing#) to answer three questions below.
  1.  **Does it worth spending a long time talking with the same people?**
  2.  **What kind of people are more intended to become our customer.**
  3.  **At which time slot, will marketing calls have a higher success rate?**

Before answer these questions, we need to take a look at our dataset to know what information we obtain.

    df = pd.read_csv('bank-additional-full.csv', sep=';')
    df.shape #(41188, 21)

From above, we know the shape of the dataset, and detailed descriptions are in [Data Info Page](https://github.com/jackie-sun7/Bank-Market-Strategy/wiki/Data-Info). This information can be set into 4 categories: personal, last contact, and economic attributes. Personal information helps us answer to question 2 to 




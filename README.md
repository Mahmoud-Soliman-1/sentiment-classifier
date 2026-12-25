# Tweet Sentiment Score

A small Python exercise scores sample tweets by counting positive and negative words.

## Question
Does a word-list score label each sample tweet as positive or negative, and how does the score relate to retweet counts?

## Data
`project_twitter_data.csv` contains 19 sample tweets with retweet and reply counts. The README describes the examples as fake data. Positive and negative word lists are included; no upstream source is documented.

## Method
The notebook strips punctuation, counts words from each list, calculates a net sentiment score, writes `resulting_data.csv`, and plots net score against retweets.

## Results
The repository includes 19 scored output rows. It does not report held-out accuracy or model evaluation, so this is a rule-based demonstration rather than a validated classifier.

## Tools
Python, pandas, Matplotlib, Jupyter Notebook.

## Files and run instructions
- [Notebook](sentiment-classifier.ipynb)
- [Input examples](project_twitter_data.csv)
- [Scored output](resulting_data.csv)
- [Positive words](positive_words.txt) and [negative words](negative_words.txt)

Open the notebook in Jupyter and run its single code cell from this repository directory.

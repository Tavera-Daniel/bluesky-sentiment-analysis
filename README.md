# Bluesky Sentiment Analysis: Facial Recognition & AI Smart Glasses

A Python pipeline that collects public Bluesky posts on a chosen topic and measures public sentiment using VADER. Built for a university research project on the ethics and privacy of facial recognition and AI smart glasses.

## What it does
1. **Collects posts** from Bluesky's API using the official `atproto` Python library, searching by keyword (e.g. "Police cameras", "facial recognition", "smart glasses")
2. **Gets past the API limit:** Bluesky returns at most 100 posts per request, so a cursor-based loop pages through results to collect more
3. **Cleans the data** by removing blank and duplicate posts, then exports the results to CSV
4. **Scores sentiment with VADER**, which gives each post a compound score from -1 (most negative) to +1 (most positive):
   - Positive: score ≥ 0.05
   - Negative: score ≤ -0.05
   - Neutral: anything in between

## Results
The pipeline collected 1,537 posts across three searches (smart glasses, facial recognition and police cameras). VADER classed 665 as positive and 872 as negative.

### Word clouds
Words are sized by how often they appear in each group of posts.

![Most common words in negative posts](images/all3_negative.png)
![Most common words in positive posts](images/all3_positive.png)

Both groups share the same core topic words (surveillance, privacy, city, license plate), because positive and negative posts discuss the same issues. The differences show up in the smaller words: negative posts mention *secretly*, *fear*, *arrested* and *ban*, while positive posts lean toward *safety*, *security* and *transparency*.


## Limitations
VADER scores posts based on individual words, so it can misread sarcasm. Posts were reviewed manually rather than relying on the scores alone, and irrelevant posts were removed by hand.

## How to run it
1. Open the script in Google Colab or Jupyter
2. Install the requirements: `pip install -r requirements.txt`
3. Create a Bluesky **app password** (Settings → Privacy and security → App passwords). Never use your main password, and never commit it to GitHub
4. Add your handle and app password to the login lines, or store them in Colab Secrets
5. Change `search_query` to the topic you want and run the script

## Tools
Python · atproto · pandas · vaderSentiment · Google Colab

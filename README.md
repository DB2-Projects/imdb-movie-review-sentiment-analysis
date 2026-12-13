Project Overview

I used Python and Jupyter Notebook to analyze an IMDb dataset containing 50,000 movie reviews. My focus is on review length, audience sentiment, and the distribution of positive and negative opinions. My goal is to demonstrate how Python can be used to prepare text data, analyze sentiment, and summarize results.

The 4 key areas of focus:

*Review Length Analysis:
-Examines review word counts and the distribution of review lengths.

*Text Preparation:
-Converted reviews to lowercase, standardized spacing, and removed empty text entries while preserving the original reviews.

*Sentiment Analysis:
-Applied VADER to calculate compound sentiment scores and classify reviews as positive, negative, or neutral.

*Sentiment Results and Visualization:
-Compares sentiment counts and percentages, visualizes compound scores, and examines examples of positive, negative, and neutral reviews.

Tools Used:

Python, Jupyter Notebook, Pandas, Matplotlib, NLTK, VADER Sentiment Analysis.

Key Findings from Analysis:

*65.58% of reviews were classified as positive.
*33.75% of reviews were classified as negative.
*0.67% of reviews were classified as neutral.
*Positive reviews had an average compound score of 0.859, compared to -0.784 for negative reviews.
*VADER had difficulty interpreting sarcasm, mixed opinions, and context in some reviews.

Relevance

Businesses can use sentiment analysis to examine customer feedback and identify patterns in opinions. I used this project to analyze a large collection of written reviews and summarize audience sentiment. Similar methods could be applied to customer feedback in retail, healthcare, hospitality, and other industries.

Dataset Information

Data Source – IMDb Dataset of 50K Movie Reviews published by Lakshmi Narasimhan via Kaggle.
https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

Scope & Limitations

The dataset contains 50,000 movie reviews. VADER was used to classify reviews as positive, negative, or neutral. The classifications were not independently verified for accuracy. Results reflect patterns within this dataset and may not represent all movie audiences.

-Product Review Scraper with Keyword Sentiment

Course: Python Application Programming (CSU1162 / CSU1162P), Shoolini University
Student: Parnika Verma (GF202566236)
Question set: P6-Q15, End-Term Practical Examination

-About

A phone accessories brand wants a quick sentiment summary of the reviews on its product page before a sale. This program scrapes the reviews from an HTML file, scores each one with a small keyword method, checks the result against the star rating, and plots the findings.

-What the program does
Reads reviews.html with BeautifulSoup and picks out every div.review: reviewer, star rating (data-stars), date and text.
Lowercases the text and splits it into a set of words.
Scores each review as |text ∩ positive| − |text ∩ negative| and labels it Positive (score > 0), Negative (score < 0) or Neutral (score = 0).
Positive words: great, excellent, fast, love, sturdy, worth
Negative words: poor, slow, broke, waste, bad, heats
Compares the label with the stars (4-5 positive, 3 neutral, 1-2 negative) and marks each review as Match, Conflict, Mild mismatch or No rating.
Handles a missing data-stars attribute with try-except (the rating is stored as NaN and the review is kept).
Draws a seaborn countplot of the labels and a stripplot of stars by label, saved as sentiment_plots.png.


Files
GF202566236_P6-Q15.py - Main program
reviews.html - Review data exactly as given in the question
sentiment_plots.png	- Countplot and stripplot saved by the program
output.txt - Console output of the final run
LLM_Prompt.txt - Prompt used to get the first draft of the code


-How to run

Requires Python 3 and these libraries:

pip install beautifulsoup4 pandas numpy seaborn matplotlib

Keep reviews.html in the same folder as the script, then run:

python GF202566236_P6-Q15.py

The results print in the terminal and the plots are saved as sentiment_plots.png.


-Results
Reviewer	Stars	Score	Label	Check
Anu	5	+4	Positive	Match
Vik	2	-2	Negative	Match
Sam	4	0	Neutral	Mild mismatch
Ira	5	-3	Negative	Conflict
Raj	missing	0	Neutral	No rating
Lee	1	0	Neutral	Mild mismatch

Label counts: 3 Neutral, 2 Negative, 1 Positive.

Sentiment plots

Limitation

Matching is on exact words only. Lee's review ("Love the design but it heats badly") scores 0 because "badly" is not in the negative set, even though the review is a 1-star complaint.

Libraries used

BeautifulSoup, pandas, numpy, seaborn, matplotlib

# Coco — Café Recommendation App

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/madisonajin-bot/coco/blob/main/coco.ipynb)

A small Python app that helps consumers find cafés based on customer ratings, affordability, and customer experiences.

> A project for MIST 4600 (Computer Programming in Business) at UGA's Terry College of Business, Fall 2026.

## Problem

Consumers looking for a café often have to compare numerous reviews, ratings, and prices before deciding where to visit. Some cafés may have excellent coffee but limited seating, while others may be affordable but have lower customer satisfaction.

My app helps consumers decide which cafés to visit by comparing overall ratings, customer feedback, coffee quality, atmosphere, and affordability.

## What it does

The app answers three sub-questions using café data and combines the results into a list of recommended cafés.

| # | Sub-question | How the app answers it |
|---|---|---|
| 1 | **Ratings:** Which cafés have the highest overall ratings and most consistent positive feedback? | Groups cafés by name and city, compares their average ratings and review counts, and analyzes customer sentiment using Gemini. |
| 2 | **Affordability:** Which top-rated cafés offer the best balance of quality and affordability? | Filters cafés with ratings of at least 4.0 and sorts them by the cost for two people using pandas. |
| 3 | **Customer experience:** How do cities compare on coffee quality, seating, and Wi-Fi? | Sends written customer reviews to Gemini for classification and compares the results across cities using pandas. |

**Together:** The app identifies highly rated and affordable cafés while providing insights into customer experiences to help consumers decide where to visit.

## How to run it

1. Click Open in Colab above, or open `coco.ipynb` from this repository in Google Colab.
2. Put `reviews.csv` in your Google Drive, in the same folder as the notebook.
3. Get a Gemini API key at [Google AI Studio](https://aistudio.google.com/apikey).
4. In Colab, click the key icon on the left (Secrets), add a secret named `GOOGLE_API_KEY`, and turn on Notebook access.
5. Choose **Runtime → Run all**. Allow access to Google Drive when Colab asks.

The Gemini classification uses up to five reviews per city with a four-second pause between API calls, so it may take several minutes.

Never type your Gemini API key directly into the notebook because this repository is public.

## Example output

### Sub-question 1: Ratings

The dataset contains 775 customer reviews across 10 cities. The app compares café ratings to identify highly rated locations.

| Café | City | Overall rating |
|---|---|---:|
| Le Flamington | Pune | 4.9 |
| Zolocrust - Hotel Clarks Amer | Jaipur | 4.8 |
| Mleko | Ahmedabad | 4.8 |
| SLAY Coffee Bar | Bangalore | 4.8 |
| Roastery Coffee House | Jaipur | 4.5 |

Le Flamington has the highest listed rating at 4.9 out of 5. Several other cafés have ratings of 4.8, giving consumers multiple highly rated options.

### Sub-question 2: Affordability

The app identifies cafés with ratings of at least 4.0 and compares their cost for two people.

| Café | Rating | Cost for two |
|---|---:|---:|
| Cocoa Patisserie and Bakery | 4.1 | ₹250 |
| SLAY Coffee Bar | 4.8 | ₹400 |
| The Nest | 4.3 | ₹400 |
| The Grey House Cafe | 4.0 | ₹450 |
| Your Own Brew Cafe | 4.5 | ₹500 |

Cocoa Patisserie and Bakery is the most affordable option in this shortlist. SLAY Coffee Bar offers a strong balance between a high rating and an affordable price.

### Sub-question 3: Customer experience

Gemini analyzes written customer reviews to identify feedback about different aspects of the café experience.

| Category | What Gemini analyzes |
|---|---|
| Sentiment | Overall customer satisfaction |
| Coffee quality | Customer opinions about coffee quality and taste |
| Seating | Customer feedback about seating and comfort |
| Wi-Fi | Customer feedback about internet availability and quality |

The classified reviews are grouped by city using pandas to compare customer experiences. See the city comparison output in the notebook for the results from the latest Gemini run.

Since only a sample of reviews is classified, the results provide general insights rather than a complete assessment of every café in each city.

### The recommendation

| Café | Rating | Cost for two | Recommended for |
|---|---:|---:|---|
| Cocoa Patisserie and Bakery | 4.1 | ₹250 | Lowest budget |
| SLAY Coffee Bar | 4.8 | ₹400 | Balance of rating and affordability |
| The Nest | 4.3 | ₹400 | Affordable alternative |
| The Grey House Cafe | 4.0 | ₹450 | Budget-friendly option |
| Your Own Brew Cafe | 4.5 | ₹500 | High rating within budget |

**Recommendation for the consumer:** Visit SLAY Coffee Bar for a strong balance between quality and affordability. For consumers with a smaller budget, Cocoa Patisserie and Bakery is a more affordable option. Consumers can also use the Gemini-generated feedback to consider coffee quality, seating, and Wi-Fi when making their final decision.

## Data

`reviews.csv`: A Zomato café review dataset containing 775 customer reviews across 10 cities in India.

| Column | Description |
|---|---|
| Index | Row number |
| Name | Café name |
| Overall_Rating | Overall café rating |
| Cuisine | Cuisine offered by the café |
| Rate for two | Estimated cost for two people |
| City | City where the café is located |
| Review | Written customer review |

The dataset contains structured information such as ratings and prices, along with unstructured customer reviews that are analyzed using Gemini.

## Built with

- Python and pandas, in Google Colab
- Google Gemini API through the `google-genai` library: classifying customer reviews
- GitHub: hosting the project notebook, dataset, and documentation

## AI Use Disclosure

- **I used AI tools:** Yes
- **Tools:** ChatGPT
- **What I asked:** To help organize the notebook, develop Python functions, create a class, integrate the Gemini API, troubleshoot errors, and format the README.
- **What I added, changed, or fixed in the AI's output:** the functions and text.
- **What I designed and wrote entirely myself:** the project sub-questions
- **I understand every line of code I am submitting:** Yes

## Author

Madison Jin · MIST 4600, Fall 2026

# Creative Game Finder

My app allows Steam Game players who are interested in art, interior design, and creativity decide the games they want to buy by comparing their creative features, player ratings, and gameplay value

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
Steams has thousands of games which makes it difficult for players with art, design, and creative interests to find games that match their interests while also offering good ratings and value for their money.

## What it does
My app answers three questions:
1. **Sub-question 1:** Which Steam games have descriptions that match the creative interest a player chooses from a menu?
2. **Sub-question 2:** Of those games, which 10 have the highest percent of positive reviews, counting only games with at least 1,000 reviews?
3. **Sub-question 3:** Which of those top-rated games are on sale on Steam today? (CheapShark)

## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- Coming soon: my outside tool

## How to run it
1. Click **Open in Colab** above, or open `family_game_night_picker.ipynb` from this repository in [Google Colab](https://colab.research.google.com).
2. Put `steam_games.csv` (in this repository) in your Google Drive, in the same folder as the notebook.
3. Get a free Gemini API key at [aistudio.google.com](https://aistudio.google.com) (use a personal Gmail account). In Colab, click the key icon on the left (Secrets), add a secret named `GOOGLE_API_KEY` with your key as its value, and turn on **Notebook access**.
4. Choose **Runtime → Run all**. Allow access to Google Drive when Colab asks. The last cell takes about 30 seconds.

Never type your Gemini key into the notebook: this repository is public.

## Example output
Coming soon

## AI Use Disclosure
- **I used AI tools:** Yes
- **Tools:** Claude
- **What I asked:** to draft the notebook's code and text cells from my question, sub-questions, and plan.
- **What I added, changed, or fixed in the AI's output:** chose the user, the decision, and the sub-questions; set the cutoffs (100,000 reviews, 90% positive); checked every result against the data.
- **What I designed and wrote entirely myself:** the project idea and the recommendation.
- **I understand every line of code I am submitting:** Yes

## Author
Nandini Reddy Chinthapanti

# Pokémon Card Price Scraper

A simple **Python** script for automatically scraping the current prices of the top 100 most expensive Pokémon cards from [pokemoncardprices.io](https://pokemoncardprices.io/top-100-pokemon-cards) and saving them to a CSV file.

This scraper was created to collect data for the group data visualization project: **[Pokemon-Data-Visualisation](https://github.com/HiczHicz/Pokemon-Data-Visualisation)**.

---

## How It Works

1. Opens the first 4 pages of the *Top 100 Pokémon Cards* ranking in **Google Chrome** using **Selenium**.
2. Parses the HTML with **BeautifulSoup4** and extracts the following details for each card:
   * `name`, `set`, `number`, and `rarity`,
   * prices for variants: `1st Edition Holofoil`, `Unlimited Holofoil`, `Holofoil`, `Normal`, and `Reverse Holofoil`,
   * the current scraping date (`Date`).
3. Flattens the data structure using `pandas.json_normalize()` and saves the output to `pokemon_cards.csv` (semicolon `;` delimiter, `UTF-8` encoding). If the file already exists, new records are appended (`mode='a'`).

---

## Requirements & Usage

1. Make sure you have **Google Chrome** installed.
2. Clone the repository and install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the script:
   ```bash
   python scraper.py
   ```
4. The results will be saved (or appended) to `pokemon_cards.csv`.

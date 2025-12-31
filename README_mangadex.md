# MangaDex API: Exploring Manga Data

A data collection and analysis project using the MangaDex REST API to explore trends in manga publications.

## Motivation

As a manga reader, I wanted to explore what data is available through APIs and practice working with JSON responses. This project demonstrates how to connect to a public API, extract data, and analyze it using pandas.

## Key Findings

- **Publication Status:** Most recent manga are ongoing (newly started series)
- **Demographics:** Josei (adult women) content is surprisingly well-represented in recent publications
- **Languages:** Japanese dominates (~70%), but Korean manhwa has a growing presence

## Skills Demonstrated

- REST API requests with Python `requests` library
- JSON parsing and data extraction
- Error handling for API connections
- Data wrangling and CSV creation
- pandas analysis (groupby, value_counts)
- Data visualization (bar charts, pie charts, stacked bars)

## API Information

**MangaDex API**
- Documentation: https://api.mangadex.org/docs/
- Base URL: https://api.mangadex.org
- Authentication: Not required for public endpoints

**Endpoints Used:**
- `/manga` - Search and retrieve manga data with filters

## Files

- `mangadex_api_analysis.ipynb` - Complete notebook with data gathering and analysis
- `mangadex_manga.csv` - Dataset of 100 recent manga titles

## How to Run

1. Clone this repository
2. Install requirements: `pip install requests pandas matplotlib`
3. Run the notebook

Note: The API is free and doesn't require authentication for this use case.

## Sample Visualizations

The notebook includes:
- Bar chart of publication status distribution
- Stacked bar chart of demographics by status
- Pie chart of original language distribution

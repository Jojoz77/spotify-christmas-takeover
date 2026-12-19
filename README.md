# The Christmas Takeover: Spotify Global Top 200

**Team:** Jinfeng Zhang (individual project)

**One-sentence insight:** The 15 selected Christmas-titled tracks gradually returned to Spotify's Global Top 200 during the 2020 holiday season, reached full chart membership on December 24–26, and dropped to four tracks on December 27.
## Live Demo

- [View the Interactive D3 Animation](https://jojoz77.github.io/spotify-christmas-takeover/observable/christmas_takeover_playable.html)
- [Published Observable D3 Notebook](https://observablehq.com/@jojoz777/the-christmas-takeover-spotify-global-top-200)
- [Project Report](REPORT.md)
- [Project Proposal](PROPOSAL.md)
- Presentation Video: Coming soon

Use the play button or date slider to explore how 15 selected Christmas songs enter and leave the Spotify Global Top 200 between November 1, 2020, and January 7, 2021.
## Dataset

Khanh Bui, [Spotify Top 200 Daily Global 2017–2021](https://www.kaggle.com/datasets/c0lydxmas/spotify-top-200-daily-global-2017-2021), Kaggle. License listed by Kaggle: Attribution 3.0 IGO (CC BY 3.0 IGO).

The raw JSON archive is available on Kaggle. The project uses a daily summary and a smaller processed dataset of 15 selected tracks over 68 days.

## How to Run the Notebook

1. Download the original ZIP dataset from the Kaggle link above.
2. Make sure the downloaded file is named `archive.zip`.
3. Open [spotify_analysis_organized.ipynb](altair/spotify_analysis_organized.ipynb) in Google Colab.
4. Upload `archive.zip` to the Colab working directory without extracting it.
5. Select **Runtime → Run all**.

The notebook performs data preparation, data analysis, generates the Altair visualizations, and exports the processed CSV files for the D3 animation.

Only one ZIP file is required.

## Repository structure

```text
README.md
PROPOSAL.md
REPORT.md
data/
    christmas_daily.csv
    spotify_christmas_animation.csv
data_preparation/
    spotify_analysis_organized.ipynb
altair/
    spotify_analysis_organized.ipynb
    christmas_heatmap.html
    christmas_trends.html
observable/
    christmas_takeover.html
    christmas_takeover_playable.html
figures/
    altair_heatmap.png
    altair_line_chart.png.png
    d3_animation.png
```

The Colab notebook contains both data preparation and Altair visualization code. The same notebook can be placed in both folders, or split into separate preparation and plotting notebooks.

## Reproduce

1. Download the original ZIP archive from Kaggle.
2. Run the data preparation and Altair cells in the Colab notebook, adjusting the ZIP filename as needed.
3. Save the processed CSV files to `data/`.
4. Open the Altair HTML files in a browser, or run the notebook.
5. Open the published Observable notebook to interact with the D3 animation.

The tag "Christmas" is based on a case-insensitive keyword search in the track title. On-chart and off-chart status means membership in the daily Global Top 200, not total plays or chart rank.

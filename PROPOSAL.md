# The Christmas Takeover: Spotify Global Top 200

## 1. Overview

**Team:** Jinfeng Zhang (individual project)

**Objective:** I want to explore how Christmas music returns to Spotify's Global Top 200 as Christmas gets closer and how quickly it leaves afterward. I will use an animation to follow individual songs as they enter and leave the chart.

**Importance:** I am interested in music, and I think it is interesting that songs released many years ago can become popular again during the same holiday every year. This project helps me understand how people's listening choices change with the season.

## 2. The Insight

**Hypothesis:** I expect Christmas songs to enter the chart at different times in November and December, stay on the chart together around Christmas, and disappear much more quickly after the holiday. I also expect certain songs, such as Mariah Carey's "All I Want for Christmas Is You," to appear earlier than most other songs.

**Why animation:** My animation will focus on tracking individuals through change, order and timing, and rate of change. Each song will keep its identity while moving between two groups, "Off chart" and "On chart." This should make the difference between gradual entry and rapid exit easier to follow.

**Why not static:** A line chart can show how many Christmas songs are on the chart, but it cannot show which individual songs enter or leave. A heatmap can display each song's complete history, but a viewer needs to scan across rows and dates to understand the order of changes. An animation can highlight the timing of those changes and let the viewer follow the same songs as they move between groups.

## 3. Prior Work

My inspiration comes from the D3 [Bar chart transitions example](https://observablehq.github.io/notebook-kit/ex/d3/bar-chart-transitions) and Mike Bostock's [Object Constancy](https://bost.ocks.org/mike/constancy/). Instead of changing bar lengths or moving items according to ranks, I will use labeled song cards that move between two chart-membership groups, with a stable track ID, a date slider, and play/pause controls.

## 4. Data

**Data source:** Khanh Bui, [Spotify Top 200 Daily Global 2017–2021](https://www.kaggle.com/datasets/c0lydxmas/spotify-top-200-daily-global-2017-2021), Kaggle.

**License:** Attribution 3.0 IGO (CC BY 3.0 IGO), as listed on the Kaggle data card.

**Data volume:** The raw archive contains 1,834 JSON files. The combined track-level data contains 365,800 rows across 1,829 observed dates, with 200 records per observed day. Each original daily table contains 33 columns. I will retain six fields for the main analysis: track ID, song name, primary artist, date, popularity score, and position in the source file.

**Data richness:** The dataset contains track names, Spotify IDs, artist information, genres, audio features, popularity scores, and dates. I mainly need song identity, title, artist, and daily presence on the Global Top 200 chart.

**Animation driver:** The date column, `time`, will drive the animation. The state of each song is determined by whether its track ID appears in the chart on that date.

**Size plan:** I will identify Christmas-related tracks using a case-insensitive search for "Christmas" in the song title. I will aggregate the full dataset into daily counts for a historical overview, then focus on the 15 matching tracks with the most days on the chart during November 1, 2020–January 7, 2021. A complete table of song-date combinations will allow the same 15 items to be tracked across the 68-day period, using only 1,020 rows in Observable. This is much smaller than loading all of the original data in a browser.

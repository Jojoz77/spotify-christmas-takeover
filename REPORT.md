# The Christmas Takeover: Spotify Global Top 200

**Jinfeng Zhang | Individual project | CS39579 Data Visualization**

[View the Live Interactive D3 Animation](https://jojoz77.github.io/spotify-christmas-takeover/observable/christmas_takeover_playable.html)

## 1. Question and Data

For this project, I wanted to find out how Christmas songs become popular again every year. I was curious about when these songs start appearing on the Spotify Global Top 200, whether they enter the chart together or at different times, and how long they remain after Christmas.

I used the Kaggle dataset *Spotify Top 200 Daily Global 2017–2021*, uploaded by Khanh Bui [1]. The Kaggle data card lists its license as Attribution 3.0 IGO (CC BY 3.0 IGO). The raw data comes in separate JSON files with information about songs appearing in the daily Global Top 200, including track ID, title, artist, genre, audio features and popularity. Each daily table has 33 original columns. I combined the daily files into one pandas DataFrame in Google Colab and kept the six fields needed for my analysis: ID, song name, primary artist, date, popularity and position in the file.

After combining the files, the dataset contained 365,800 records, covering January 2, 2017 to January 9, 2022. There were 1,829 observed dates, each containing exactly 200 records. I found 7,643 unique track IDs and 1,254 unique primary artist names. I checked for missing values in my selected columns and duplicate rows, including duplicates based on track ID and date. Both checks returned zero. However, when I compared the observed dates with a complete calendar, I found five missing days. I did not replace these missing dates with zero because no data does not mean no Christmas songs were on the chart.

I converted the date column into datetime format and extracted the year and month. To identify Christmas music, I created a Boolean column that checks whether a song title contains the word "Christmas," regardless of capitalization. This is a simple and reproducible definition, although it does not identify every holiday song.

I first counted matching songs for each observed day across the full dataset. After seeing the seasonal patterns, I focused on the 2020 holiday season, from November 1, 2020 to January 7, 2021. I chose the 15 matching tracks with the most days on the chart during this period. I created a table containing every combination of the 15 tracks and 68 observed dates, including days when the songs were not on the chart. The result was 1,020 rows. This processed table is used by both my detailed static heatmap and my animation.

## 2. The Insight

During the 2020 holiday season, the 15 selected Christmas-titled tracks entered Spotify's Global Top 200 gradually, increasing from one on November 1 to all 15 on December 24–26, but only four remained on December 27 and none remained by January 1, 2021. Mariah Carey's "All I Want for Christmas Is You" led this return with 61 days on the chart during the study period, compared with 54 days for Wham!'s "Last Christmas," showing that individual songs returned at different times but left in a much more concentrated period after Christmas.

## 3. Static vs. Animated

I made two static visualizations using Altair. My first chart was a line chart showing the daily number of Christmas-titled songs in the Global Top 200 across the entire dataset. This gives an overview of the seasonal pattern. There is a clear spike every December, followed by a sharp decrease after Christmas. The counts on Christmas Day were 45 in 2017, 50 in 2018, 55 in 2019, 59 in 2020, and 55 in 2021. In fact, all ten dates with the highest counts in the dataset were December 24 or December 25.

On December 25, 2020, 59 of the 200 tracks had the word "Christmas" in their titles, representing 29.5% of the chart entries that day. This does not mean that they received 29.5% of the streams, because the count measures tracks, not plays. The line chart is useful because a viewer can immediately see the repeated annual pattern without waiting for an animation.

![Altair line chart showing annual Christmas music trends](figures/altair_line_chart.png.png)

*Annual Christmas music trends in the Spotify Global Top 200, 2017–2021.*

For a more direct comparison with the animation, I created a second Altair visualization: a heatmap of the same 15 selected tracks over the 68-day period. Each row represents a song and each column represents a date. A green rectangle means the song appeared on the chart, and a light gray rectangle means it did not.

<table>
<tr><th>Altair static heatmap</th><th>D3 animation (January 7, 2021)</th></tr>
<tr>
<td valign="top"><img src="figures/altair_heatmap.png" alt="Actual Altair heatmap showing the daily chart status of fifteen songs across the 2020 holiday season" width="100%"></td>
<td valign="top"><img src="figures/d3_animation.png" alt="Actual Observable animation screenshot with fifteen songs off chart and zero songs on chart on January 7, 2021" width="100%"></td>
</tr>
</table>

*Figure 1. Side-by-side comparison of my actual Altair and Observable outputs. The heatmap displays the complete period, whereas the animation screenshot captures its final state. The [published interactive notebook](https://observablehq.com/@jojoz777/the-christmas-takeover-spotify-global-top-200) shows the movement between dates.*

The heatmap is a strong static chart. For example, if I want to compare how long two songs remained on the chart, or see whether a song briefly left and returned, the heatmap is easier to use. I do not need to remember earlier frames or move a slider. I can also see many songs' histories at once.

However, my main interest is not just the total length of each song's appearance. I want the viewer to experience the order in which the songs return and the difference in how they enter and leave the chart. In the heatmap, the viewer must compare several rows and mentally follow their changes across columns. In my animation, the songs start as labeled cards, mostly in the off-chart group. As the date moves forward, the cards move into the on-chart group while keeping their names and identities. Around Christmas, the on-chart group becomes full. Right after December 26, most cards return to the off-chart group in a single daily change.

This movement is the part of the story that I think animation communicates more naturally. For example, a viewer can follow Mariah Carey's song from the beginning, watch other songs join it, and then see the majority leave together. The static charts can certainly reveal the same underlying facts, especially the heatmap, but the animated view makes the sequence and collective movement more immediate. It is not necessarily better for looking up exact values; it is better suited to showing the process as it unfolds.

## 4. Design Decisions

I used D3 in Observable to build the main animation. Instead of a traditional line chart or bar chart race, I divided the display into two groups: "Off chart" on the left and "On chart" on the right. Horizontal position represents a categorical chart status. Vertical position separates the cards so their labels remain visible; it does not represent a song's rank or popularity. Cards have the same size because they represent individual tracks, not their stream counts or popularity measurements.

I used green for songs that are on the chart and gray for songs that are off the chart. I applied a similar color scheme to the heatmap so that the meaning of the colors remains consistent between the two views. The song name and artist are displayed on each card to help the viewer recognize it. I also added a count to each group's heading.

One important decision was using the Spotify track ID as the key function in the D3 data join. My join uses the form `data(frame, d => d.id)`. A song title alone is not a reliable identifier because different artists or different versions of a recording can have the same title. Using an ID keeps each song connected to the same visual element across frames. This follows the idea of object constancy discussed in class and in Mike Bostock's example [3]. The movement between groups is therefore the movement of the same track, not the creation of a different card for every day.

For timing, I used a 350-millisecond transition with cubic-in-out easing, and the automatic playback advances approximately every 500 milliseconds. I chose a short transition so the movement is visible without making the viewer wait through a long animation. The easing makes the movement between groups smoother. The date advances in regular daily steps; the visual easing only affects the movement of cards, not the dates themselves.

I also added a play/pause button and a date slider, so viewers can explore at their own speed. The date label shows which day is being displayed. A viewer can pause at Christmas, compare nearby days, or go backward to see when a particular song first appears. Hover details provide another way to inspect the individual songs. These controls help reduce the problem of having to remember a previous animation frame.

## 5. Limitations

One major limitation is my definition of Christmas music. I only looked for "Christmas" in the song title. Holiday songs such as "Jingle Bell Rock" and "Santa Tell Me" are not included under this definition, even though they are commonly associated with Christmas. A title containing "Christmas" is also not a guarantee that the song is a holiday song. My results therefore describe Christmas-titled tracks rather than every Christmas song on Spotify.

Another limitation is that the 15 tracks are selected based on the number of days on the chart during the 2020 holiday season. They are a useful group to track, but they are not representative of every track that appears on the holiday chart. Also, the animation follows only one season. The long-term line chart provides context, but I cannot assume every individual song behaved the same way in other years.

The dataset only records the Global Top 200. A track that is off the chart may still receive many streams; I cannot conclude that nobody was listening to it. Similarly, the Spotify popularity score is not the same as the original daily chart rank or a daily stream count, so I did not use that score to make conclusions about historical listening volume. Recording versions are tracked separately when they have different Spotify IDs. Only the first listed artist is retained in the processed data.

Finally, the smooth movement between two chart states does not mean that I know exactly when a song entered or left within a day. The data is daily, and the transition is an illustration of the difference between two observed states. Fast playback could also make it difficult to remember individual changes. The slider and the static heatmap help with this limitation. With more time, I would improve the holiday-song classification, compare multiple years in the animation, and add a way to highlight one selected track.

Overall, this project shows that seasonal music can return gradually but leave the chart very quickly. The Altair charts help with comparison and exact historical patterns, while the D3 animation highlights the timing and movement of individual songs.

## 6. References

1. Khanh Bui. *Spotify Top 200 Daily Global 2017–2021*. Kaggle. [Dataset and license information](https://www.kaggle.com/datasets/c0lydxmas/spotify-top-200-daily-global-2017-2021).
2. Observable / D3. *Bar chart transitions*. [Example](https://observablehq.github.io/notebook-kit/ex/d3/bar-chart-transitions).
3. Mike Bostock. *Object Constancy*. [Article](https://bost.ocks.org/mike/constancy/).
4. Jinfeng Zhang. *The Christmas Takeover: Spotify Global Top 200*. [Published Observable notebook](https://observablehq.com/@jojoz777/the-christmas-takeover-spotify-global-top-200).

Data was filtered and aggregated from reference [1]. The visualizations are based on these processed data; the prior work informed the design and use of object constancy.

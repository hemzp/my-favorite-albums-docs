<span class="audience both">For everyone · Reference</span>

# Glossary

**Audience:** Music fans and R developers. Terms marked *(dev)* are mostly for developers.

| Term | Meaning |
| :--- | :--- |
| Album | A full-length record. In the data, one row is one album on one year's list. |
| album_data *(dev)* | The R data frame that holds the full CSV file. `app_ui.R` creates it, and every function reads it. |
| Artist | The band or solo musician who made the album. The app uses "artist" and "band" for the same thing. |
| CSV *(dev)* | "Comma-separated values." A text file in which each line is a row and commas separate the columns. The app's data is in `data/album-rankings.csv`. |
| EP | An "extended play" record. An EP is shorter than a full album and usually has four to six songs. |
| Flag | A column that holds a fixed value when it applies and is empty otherwise. Vinyl, EP, and Live are flags. |
| Input *(dev)* | The current value of a control, read in the server as `input$<ID>`. |
| Live album | An album recorded at a concert, as opposed to a studio album. |
| Number one album | The album with Ranking 1 in a year's list. |
| Output *(dev)* | A table, text, or chart that the server builds and stores as `output$<ID>`. |
| Ranking | The position of an album in the list for one year. Ranking 1 is the favorite album of that year. |
| Rating | A score from 0 to 10 for one album. A rating is separate from the ranking. |
| Reactivity *(dev)* | Shiny's way to update results. When an input changes, Shiny runs the code that uses it again. |
| Server *(dev)* | The function in `app_server.R` that holds the app's logic. |
| Shiny | The R package that turns R code into a web app. |
| shinyapps.io | The hosting service that runs the public copy of the app. |
| Tab | One page of the app, such as Vinyl or Favorite Artists. Each tab answers one type of question. |
| UI *(dev)* | "User interface." The layout of the page, defined in `app_ui.R`. |
| Vinyl | A mark that shows the album owner has a copy on a vinyl record. |

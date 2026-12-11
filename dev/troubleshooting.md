<span class="audience dev">Developer Guide · Reference</span>

# Troubleshooting

**Audience:** R developers who run the app on their own computer or load their own data.

For questions about the hosted web app, see the [FAQ](user/faq.md) in the user guide.

## Errors when you start the app

| Message or problem | Cause | Fix |
| :--- | :--- | :--- |
| `there is no package called 'plotly'` (or shiny, dplyr, ggplot2) | The package is missing | Run `install.packages("plotly")` with the name from the message |
| `cannot open file 'data/album-rankings.csv'` | The working directory is a different folder | Open `app.R` and click **Run App**, or select **Session > Set Working Directory > To Source File Location** |
| `could not find function "filter"` | dplyr is missing from the session | Run `library(dplyr)` before you call a function in the Console |
| `object 'album_data' not found` | The data is missing from the session | Run `source("app_ui.R")` before you call a function in the Console |
| `object 'earliest_year' not found` | The chart function needs values from `app_ui.R` | Run `source("app_ui.R")` first |
| A new tab is missing after you edit `app_ui.R` | A missing comma between `tabPanel()` blocks, or an unsaved file | Check the comma after the Vinyl `tabPanel`, save, and run the app again |
| A function returns nothing in the Console | The function ends with an assignment | Wrap the call in `print()` |

## Data problems

| Problem | Cause | Fix |
| :--- | :--- | :--- |
| An artist shows up twice in a list | Two spellings of the name | Use one spelling in every row of the Artist column |
| An artist name sorts at the top of the list | A space before the name | Delete the space in the CSV file |
| The Home tab shows one album less than your file has | Known issue in `total_album_count()` | See the [Function reference](dev/functions.md#home-functions) for the fix |
| Favorite Artists shows an empty table | The EP or Live column has no values | Clear **Exclude EPs and Live Albums**, or mark at least one EP and one live album |
| An album title is split across two columns | The title has a comma with no quotes | Put double quotes around the title in the CSV file |
| A year has two number one albums | Two rows have Ranking 1 for that year | Give each album in a year a different Ranking |

For the full column rules, see the [Data file reference](dev/data-file.md).

## Still stuck?

- Read the R error message in the Console from the first line. The first line usually names the file and the object.
- Check the [Shiny documentation](https://shiny.posit.co/r/reference/shiny/) for the function in the error.
- Open an issue on the [GitHub repository](https://github.com/UW-Example-Student/MyFavoriteAlbums/issues).

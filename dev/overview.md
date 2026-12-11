<span class="audience dev">Developer Guide · Concept</span>

# How the App Works

**Audience:** Developers who know basic R and use RStudio. Some Shiny experience helps, and this page defines the Shiny terms that you need.

**This page covers:** the tools the app uses, the parts of the code, the data model, and how a user action becomes a result on the screen. When you finish, go to [Tutorial: Run the app with your own data](dev/run-with-your-data.md).

## What you can do with the code

The source code is open on [GitHub](https://github.com/UW-Example-Student/MyFavoriteAlbums). With a local copy, you can:

- Run the app on your own computer
- Replace the sample rankings with your own lists
- Call the analysis functions from the R console
- Add new tabs

The app reads one CSV file each time it starts. The CSV file is the app's only data store, so all data changes happen in that file. Each visit to the app starts fresh.

## Tools and packages

The app is written in **R**, a language for data analysis. The developer uses **RStudio**, an editor for R. The app uses four R packages:

| Package | Job in this app |
| :--- | :--- |
| shiny | Builds the web page and connects the controls to the R code |
| dplyr | Filters, sorts, and groups rows of data |
| ggplot2 | Draws the comparison chart |
| plotly | Turns the ggplot2 chart into an interactive chart that shows values when you hover |

The public copy of the app runs on **shinyapps.io**, a hosting service for Shiny apps. The `rsconnect` folder holds the settings for that service. Deployment is outside the scope of this doc set. See the [shinyapps.io user guide](https://docs.posit.co/shinyapps.io/) for those steps.

## Key Shiny terms

Shiny splits every app into two halves that talk to each other.

- **UI (user interface):** The layout of the page. The UI defines each tab and each control, and it gives every control an ID, such as `year` or `band_name`.
- **Server:** A function that holds the app's logic. It reads the value of each control and builds the result that the page shows.
- **Input:** The current value of a control. The server reads it as `input$<ID>`, for example `input$year`.
- **Output:** A result that the server builds, such as a table or a chart. The server stores it as `output$<ID>`, and the UI shows it in the place with the same ID.
- **Reactivity:** Shiny's way to update results. When an input changes, Shiny runs the code that uses that input again. Tabs with a **Submit** button use `observeEvent()`, so their code runs only after the click.

To learn Shiny from the start, see the official [Shiny tutorial](https://shiny.posit.co/r/getstarted/).

## Parts of the app

The app has five parts. The diagram shows how they connect.

![Architecture diagram: app.R loads every file, and all tabs share one data object](../images/architecture.png)

<p class="caption">Figure 1. app.R loads every file. app_ui.R loads the CSV into album_data, and every helper function reads it.</p>

- **app.R:** The main file. It loads the packages, loads every other file with `source()`, and starts the app with `shinyApp()`. You run this file to start the app.
- **app_ui.R:** Builds the seven tabs. It also reads the CSV file into a data frame named `album_data` and makes the lists of artists and years for the drop-down menus. Because of this, app.R loads this file first.
- **app_server.R:** Defines the server function. It holds one section for each tab, and each section calls a helper function and sends the result to an output.
- **Helper files:** Seven small files, one for each tab. Each file holds the functions for that tab, such as `number_one_album()` in `number_one_albums.R` and `missing_vinyl()` in `vinyl.R`. The functions read `album_data` and return a data frame, a text line, or a chart.
- **data/album-rankings.csv:** The data file. It is the one source of data for the full app.

## The data model

The CSV file has one row for each ranked album and eight columns. The last three columns are flags. A flag holds a fixed value when it applies and is blank otherwise.

| Column | Type | Meaning | Values |
| :--- | :--- | :--- | :--- |
| Year | Number | The year of the list | 1993 to 2025 in the sample |
| Ranking | Number | Position in that year's list | 1 is the top album |
| Album | Text | Album title | Any text |
| Artist | Text | Band or solo musician | Any text |
| Rating | Number | The developer's score for the album | 0 to 10 |
| Vinyl | Flag | The developer has the album on vinyl | `v` or blank |
| EP | Flag | The record is an EP | `EP` or blank |
| Live | Flag | The record is a live album | `Live` or blank |

The helper functions match these column names and flag values exactly. If you use your own data, keep the same names, spelling, and capital letters. For the full rules, see the [Data file reference](dev/data-file.md).

## How a request flows through the app

Here is what happens when a user looks up one year on the Top Albums by Year tab:

1. The user picks a year in the drop-down list with the ID `year` and clicks **Submit**.
2. The click triggers the `observeEvent()` block for that tab in `app_server.R`.
3. The server calls `year_albums(input$year)` from `albums_by_year.R`.
4. The function filters `album_data` to that year, sorts the rows by ranking, and returns the Ranking, Album, and Artist columns.
5. The server stores the result in `output$year_table`, and the UI shows it as a table.

Every tab follows this same pattern. To add a new tab, you add a control and an output to the UI, a function in a new helper file, and a section in the server that connects them. [Tutorial: Add a new tab](dev/add-a-tab.md) shows each step.

## Next step

Go to [Tutorial: Run the app with your own data](dev/run-with-your-data.md).

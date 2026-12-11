<span class="audience dev">Developer Guide · Tutorial</span>

# Tutorial: Add a New Tab

**Audience:** R developers who finished [Tutorial: Run the app with your own data](dev/run-with-your-data.md).

**Summary:** In this tutorial, you turn the `artist_best_album()` function into a new tab named **Best Album**. You change three files: `app.R`, `app_ui.R`, and `app_server.R`. Plan for about 15 minutes.

**Before you start:**

- The app runs on your computer with **Run App**
- `best_album.R` is in the project folder, from Part 5 of the first tutorial

## How the pieces connect

Every tab needs four things. The table shows where each one goes and the ID that links them.

| Piece | File | In this tutorial |
| :--- | :--- | :--- |
| A function that returns the result | A helper file | `artist_best_album()` in `best_album.R` |
| A line that loads the helper file | `app.R` | `source("best_album.R")` |
| A tab with a control, a button, and an output | `app_ui.R` | Input `best_band`, button `action_button5`, output `best_album_table` |
| Code that connects the input to the output | `app_server.R` | An `observeEvent()` block |

> [!WARNING]
> Every input ID and output ID must be different from all other IDs in the app. If two controls share an ID, Shiny shows only one of them, and the other has no effect.

## Step 1: Load the helper file

1. Open `app.R`.
2. After the line `source("fav_bands.R")`, add this line:

   ```r
   source("best_album.R")
   ```

`source()` runs the file, so the function exists before the server calls it.

## Step 2: Add the tab to the UI

1. Open `app_ui.R`.
2. Find the `tabPanel("Vinyl", ...)` block at the end of the `tabsetPanel()`.
3. Type a comma after the closing parenthesis of the Vinyl `tabPanel`.
4. After the comma, add this block:

   ```r
           tabPanel("Best Album",
                    htmlOutput("textBestAlbum"),
                    selectInput("best_band", "Choose a band or artist:", all_bands),
                    actionButton("action_button5", label = "Submit"),
                    tableOutput("best_album_table"))
   ```

`selectInput()` makes the drop-down list. It uses `all_bands`, the sorted list of artists that `app_ui.R` already makes. `tableOutput()` marks the place where the result appears.

## Step 3: Connect the input to the output

1. Open `app_server.R`.
2. Before the last closing brace `}` of the server function, add this code:

   ```r
     # Seventh tab - Best Album
     output$textBestAlbum <- renderUI({
       HTML("<h2>An Artist's Best Albums</h2><br>")
     })

     observeEvent(input$action_button5, {
       output$best_album_table <- renderTable({
         return(artist_best_album(input$best_band))
       })
     })
   ```

`observeEvent()` waits for a click on the Submit button. Then `renderTable()` calls your function with the artist that the user selected and sends the result to `best_album_table`.

## Step 4: Test the tab

1. Save all three files.
2. Open `app.R` and click **Run App**.

   <span class="result">A Best Album tab appears after the Vinyl tab.</span>

3. Click **Best Album**, select **Wilco**, and click **Submit**.

   <span class="result">The table shows Summerteeth (1999) and Yankee Hotel Foxtrot (2001), each with a rating of 10.</span>

If the tab is missing or the app shows an error, see [Troubleshooting](dev/troubleshooting.md).

## What you did

You added a full tab to the app: a function, a UI control, and a server block that connects them. Every tab in My Favorite Albums uses this same pattern. Use the [Function reference](dev/functions.md) to see how the other tabs call their functions.

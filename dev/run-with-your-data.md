<span class="audience dev">Developer Guide · Tutorial</span>

# Tutorial: Run the App with Your Own Data

**Audience:** R developers who know basic R syntax, such as variables and functions. You can be new to Shiny.

**Summary:** In this tutorial, you install R, run the app with your own album data, and write and test a new function. Each part explains why the steps matter. Plan for about 30 minutes.

**Before you start:**

- Permission to install software on your computer
- Your album rankings in a spreadsheet app, such as Excel or Google Sheets. To try the tutorial first, use the sample data that comes with the code.
- Optional: read [How the app works](dev/overview.md)

## Part 1: Set up R and RStudio

R runs the code, and RStudio is the editor. The app also needs four packages: **shiny** builds the web page, **dplyr** filters data, and **ggplot2** and **plotly** draw the interactive chart.

1. Install R from [cran.r-project.org](https://cran.r-project.org).
2. Install RStudio Desktop from [posit.co/download/rstudio-desktop](https://posit.co/download/rstudio-desktop/).
3. Open RStudio. In the **Console** pane, enter:

   ```r
   install.packages(c("shiny", "dplyr", "ggplot2", "plotly"))
   ```

   <span class="result">The installation is complete when the &gt; prompt appears again.</span>

> [!NOTE]
> On Linux, install your distribution's development libraries first. On Fedora, run `sudo dnf install libcurl-devel openssl-devel` in a terminal. Without them, the plotly package can fail to install.

## Part 2: Download the code

1. Go to [github.com/UW-Example-Student/MyFavoriteAlbums](https://github.com/UW-Example-Student/MyFavoriteAlbums).
2. Click **Code > Download ZIP**, then unzip the file into your **Documents** folder.

   <span class="result">The MyFavoriteAlbums-main folder holds app.R, the other R files, and a data folder.</span>

If you use Git, you can clone the repository instead:

```bash
git clone https://github.com/UW-Example-Student/MyFavoriteAlbums.git
```

`app.R` starts the app, `app_ui.R` defines the tabs, and `app_server.R` connects each tab to a function in the other files.

## Part 3: Format your data

Every function finds data by column name, so your columns must match the sample file exactly.

1. In row 1 of your spreadsheet, enter these headers: **Year, Ranking, Album, Artist, Rating, Vinyl, EP, Live**.
2. Add one row per album:

   | Column | Value |
   | :--- | :--- |
   | Year | Four-digit year of the list |
   | Ranking | Place in that year's list, with 1 as the top |
   | Album, Artist | Names, spelled the same way every time. "Smashing Pumpkins" and "The Smashing Pumpkins" count as two artists. |
   | Rating | Whole number from 0 to 10 |
   | Vinyl | `v` if you own it on vinyl, else empty |
   | EP, Live | `EP` or `Live` for that release type, else empty |

3. Save the sheet as a CSV file named `album-rankings.csv`.
4. Replace the sample file in the `data` folder with your file. Keep the file name, because `app_ui.R` reads that exact path.

Your file looks like this:

```csv
Year,Ranking,Album,Artist,Rating,Vinyl,EP,Live
1993,1,August and Everything After,Counting Crows,10,v,,
1993,4,"Everybody Else Is Doing It, So Why Can't We?",The Cranberries,8,v,,
```

For every rule, such as quotes around titles with commas, see the [Data file reference](dev/data-file.md).

## Part 4: Run the app

1. In RStudio, open `app.R` from the project folder.
2. Click **Run App** above the editor.

   <span class="result">The Console shows "Listening on http://127.0.0.1:" and a port number. The app opens with totals from your data on the Home tab.</span>

3. To stop the app, click the red **Stop** button in the Console.

**Run App** sets the working directory to the project folder, so R can find `data/album-rankings.csv`. If R shows `cannot open file`, start the app with **Run App**.

![RStudio with app.R open and the Run App button highlighted](../images/rstudio-run-app.png)

<p class="caption">Figure 1. RStudio with app.R open. The red box marks Run App. The Console at the bottom shows "Listening on http://127.0.0.1:5436" and the Home tab totals.</p>

## Part 5: Write and test a new function

Each tab calls one function. Test a new function in the Console first, because the Console shows results and errors faster than the app.

1. Select **File > New File > R Script** and enter this function, which finds an artist's highest-rated albums:

   ```r
   artist_best_album <- function(band.var) {
     band_albums <- filter(album_data, Artist == band.var)
     select(filter(band_albums, Rating == max(Rating)), Album, Year, Rating)
   }
   ```

   The first `filter()` keeps one artist's rows. The second keeps the rows with the top rating, and `select()` keeps three columns.

2. Save the file as `best_album.R` in the project folder.
3. Select **Session > Set Working Directory > To Source File Location**.
4. In the Console, load the data and the function, then call it. In the app, `app_ui.R` loads the data for you.

   ```r
   library(dplyr)
   album_data <- read.csv("data/album-rankings.csv")
   source("best_album.R")
   artist_best_album("Wilco")
   ```

   <span class="result">With the sample data, the Console shows two albums that share the top rating:</span>

   ```text
                    Album Year Rating
   1          Summerteeth 1999     10
   2 Yankee Hotel Foxtrot 2001     10
   ```

## What you did

You installed R and the four packages, loaded your own data, ran the app, and tested a new function in the Console.

## Next step

To show your new function as a tab in the app, go to [Tutorial: Add a new tab](dev/add-a-tab.md).

<span class="audience dev">Developer Guide · Reference</span>

# Function Reference

**Audience:** R developers who call My Favorite Albums functions in RStudio or add a new tab.

## Before you call a function

All functions read the global data frame `album_data`, which `app_ui.R` loads from the CSV file. To call the functions in the Console, set the working directory to the project folder, then run:

```r
library(shiny); library(dplyr); library(ggplot2); library(plotly)
source("app_ui.R")       # loads album_data, all_bands, all_years, and the year range
source("number_one_albums.R")   # then source the file that holds your function
```

> [!NOTE]
> Most data frame functions end with an assignment, so R returns the result without printing it. Wrap the call in `print()` or assign the result to a variable to see it. The examples on this page use `print()`.

## Function index

| Function | File | Returns | Tab |
| :--- | :--- | :--- | :--- |
| [`total_album_count()`](#home-functions) | home.R | Text | Home |
| [`total_band_count()`](#home-functions) | home.R | Text | Home |
| [`most_pop_artist()`](#home-functions) | home.R | Text | Home |
| [`number_one_album(var.startyear, var.endyear)`](#number_one_album) | number_one_albums.R | Data frame | Number One Albums |
| [`year_albums(year.var)`](#year_albums) | albums_by_year.R | Data frame | Top Albums by Year |
| [`albums_by_bands(band.var)`](#artist-functions) | albums_by_band.R | Data frame | Artists' Albums |
| [`band_album_count(band.var)`](#artist-functions) | albums_by_band.R | Text | Artists' Albums |
| [`band_mean_rating(band.var)`](#artist-functions) | albums_by_band.R | Text | Artists' Albums |
| [`favorite_bands(min_albums.var, live_ep.var)`](#favorite_bands) | fav_bands.R | Data frame | Favorite Artists |
| [`band_album_comparison_chart(var.artist1, var.artist2)`](#band_album_comparison_chart) | compare_bands.R | plotly chart | Artist Comparison |
| [`missing_vinyl(missing_vinyl_rating.var)`](#missing_vinyl) | vinyl.R | Data frame | Vinyl |

## Home functions

`total_album_count()`, `total_band_count()`, and `most_pop_artist()` take no parameters. Each prints one line and returns it as a string.

```r
total_band_count()
#> [1] "Artists in the database: 470"
most_pop_artist()
#> [1] "Artist with most albums in the database: Belle and Sebastian"
```

> [!WARNING]
> **Known issue:** `total_album_count()` subtracts 1 for a header row, but `nrow()` already excludes the header. The sample file has 945 albums, and the function reports 944. To fix it, change `total_albums - 1` to `total_albums` in `home.R`.

## number_one_album

Returns the Ranking 1 album for each year in a range.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `var.startyear` | Number | First year to include |
| `var.endyear` | Number | Last year to include |

**Returns:** Data frame with columns Year, Album, Artist.

**Used by:** the **Choose the Years** slider. The server passes `input$rng[1]` and `input$rng[2]`.

```r
print(number_one_album(2023, 2025))
#>   Year        Album         Artist
#> 1 2023         Guts Olivia Rodrigo
#> 2 2024 Tigers Blood    Waxahatchee
#> 3 2025  Michigander    Michigander
```

## year_albums

Returns all albums for one year, in rank order.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `year.var` | Number | Year to list |

**Returns:** Data frame with columns Ranking, Album, Artist.

```r
head(year_albums(2024), 1)
#>   Ranking        Album      Artist
#> 1       1 Tigers Blood Waxahatchee
```

## Artist functions

`albums_by_bands()`, `band_album_count()`, and `band_mean_rating()` return data for one artist. All three take the same parameter.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `band.var` | Text | Artist name, exactly as in the Artist column |

**Returns:**

- `albums_by_bands()`: data frame with Album, Year, Rating, oldest first
- `band_album_count()`: string, for example `"Number of Albums Ranked: 5"`
- `band_mean_rating()`: string with two decimals, for example `"Average Rating: 7.80"`

```r
print(albums_by_bands("Waxahatchee"))
#>              Album Year Rating
#> 1    Cerulean Salt 2013      6
#> 2        Ivy Tripp 2015      6
#> 3 Out in the Storm 2017      7
#> 4        St. Cloud 2020     10
#> 5     Tigers Blood 2024     10
band_mean_rating("Waxahatchee")
#> [1] "Average Rating: 7.80"
```

## favorite_bands

Returns up to 15 artists, highest average rating first.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `min_albums.var` | Number or text | Minimum number of ranked albums per artist. The function converts text with `as.numeric()` |
| `live_ep.var` | TRUE or FALSE | `TRUE` removes EPs and live albums before the averages |

**Returns:** Data frame with columns Artist, Rating (average), NumAlbums.

```r
print(head(favorite_bands(5, TRUE), 3))
#>             Artist   Rating NumAlbums
#> 1    Elliott Smith 9.285714         7
#> 2  Vampire Weekend 9.200000         5
#> 3 The Decemberists 9.000000        11
```

## band_album_comparison_chart

Draws one line per artist, with Year on the x-axis and Rating (0 to 10) on the y-axis.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `var.artist1` | Text | First artist name |
| `var.artist2` | Text | Second artist name |

**Returns:** Interactive plotly chart. It needs `earliest_year` and `most_recent_year`, which `app_ui.R` sets.

```r
band_album_comparison_chart("Waxahatchee", "Radiohead")
#> The chart opens in the RStudio Viewer pane.
```

## missing_vinyl

Returns albums at or above a rating that have an empty Vinyl value, highest rating first.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `missing_vinyl_rating.var` | Number or text | Lowest rating to include. The function converts text with `as.numeric()` |

**Returns:** Data frame with columns Album, Artist, Rating.

```r
print(missing_vinyl(10))
#>                                  Album     Artist Rating
#> 1 When I Was Born for the Seventh Time Cornershop     10
```

## Related pages

- [Data file reference](dev/data-file.md): the columns that these functions read
- [Tutorial: Add a new tab](dev/add-a-tab.md): how to connect a function to a tab

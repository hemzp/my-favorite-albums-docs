<span class="audience dev">Developer Guide · Reference</span>

# Data File Reference

**Audience:** R developers who load new data, and anyone who keeps their own album list for the app.

My Favorite Albums reads all of its data from one file: `data/album-rankings.csv`. Each row is one album on one year's list. The sample file has 945 albums from 1993 to 2025.

To load your own file step by step, see [Tutorial: Run the app with your own data](dev/run-with-your-data.md#part-3-format-your-data).

## Columns

| Column | Type | Required | Allowed values | Used by tab |
| :--- | :--- | :--- | :--- | :--- |
| Year | Whole number | Yes | Four digits, for example 2024 | All tabs |
| Ranking | Whole number | Yes | 1 and up. 1 is the top album of that year | Number One Albums, Top Albums by Year |
| Album | Text | Yes | Album title. Put quotes around a title that has a comma | All table tabs |
| Artist | Text | Yes | Band or artist name, spelled the same in every row | Artists' Albums, Favorite Artists, Artist Comparison |
| Rating | Whole number | Yes | 0 to 10. The sample data uses 6 to 10 | Artists' Albums, Favorite Artists, Artist Comparison, Vinyl |
| Vinyl | Flag | No | `v` if you own the album on vinyl, else empty | Vinyl |
| EP | Flag | No | `EP` if the release is an EP, else empty | Favorite Artists |
| Live | Flag | No | `Live` if the release is a live album, else empty | Favorite Artists |

## Example rows

```csv
Year,Ranking,Album,Artist,Rating,Vinyl,EP,Live
1993,1,August and Everything After,Counting Crows,10,v,,
1993,4,"Everybody Else Is Doing It, So Why Can't We?",The Cranberries,8,v,,
1993,6,MTV Unplugged,"10,000 Maniacs",8,v,,Live
1994,9,My Iron Lung,Radiohead,8,,EP,
```

Row 3 shows a live album, and row 4 shows an EP. Rows 2 and 3 put quotes around values that contain a comma.

## Rules

- Keep the header row and the column order exactly as shown.
- Give each year one album with Ranking 1. The Number One Albums tab shows one row per Ranking 1 album.
- Type each value with no extra spaces. A space before a name makes a new artist. For example, the sample file lists " Dave Matthews Band" with a leading space, so it sorts first in the artist lists.
- Spell each artist name the same way in every row. "The National" and "National" count as two artists.
- Keep at least one `EP` value and one `Live` value in the file. If a flag column is fully empty, R reads it as missing values (`NA`), and the Favorite Artists table can show no rows.

## How R reads the file

`app_ui.R` loads the file with `read.csv()`:

```r
album_data <- read.csv("data/album-rankings.csv")
```

| Column | R type after loading |
| :--- | :--- |
| Year, Ranking, Rating | integer |
| Album, Artist | character |
| Vinyl, EP, Live | character, with `""` for an empty value. A fully empty column becomes logical `NA` |

## Related pages

- [Function reference](dev/functions.md): which function reads each column
- [Troubleshooting](dev/troubleshooting.md): fixes for common data problems

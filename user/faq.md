<span class="audience user">Using the App · Reference</span>

# FAQ

**Audience:** Music fans who use the web app.

If you run the app on your own computer and see an error, see [Troubleshooting](dev/troubleshooting.md) in the Developer Guide.

## What is the difference between a rating and a ranking?

A rating is a score for the album, from 0 to 10. A ranking is the album's place on that year's list. An album can rank 1 and still have a rating of 9, because a ranking compares albums in one year only. For more terms, see the [Glossary](glossary.md).

## Why do I need to click Submit on some tabs?

The Top Albums by Year, Artists' Albums, Favorite Artists, and Vinyl tabs update only after you click **Submit**. The Number One Albums and Artist Comparison tabs update as soon as you change a value.

## Why does Artist Comparison show artists I did not choose?

The app picks two artists at random each time the page loads. Select your own artists in **First band or artist** and **Second band or artist**.

## How does "Exclude EPs and Live Albums" change my results?

When the box is selected (the default), the app removes EPs and live albums before it calculates averages. For example, Nirvana's *Unplugged in New York* is a live album, so it drops out of Nirvana's average.

## Why does Favorite Artists show fewer than 15 artists?

Few artists have that many ranked albums. Select a lower number in **Minimum number of albums**. The default is 10, which is a high bar.

## What albums does the Vinyl tab show?

Albums at or above the rating that you select, with no vinyl copy in the collection. Select **9 and higher** to see albums rated 9 or 10.

## Why is the Home tab album count one less than expected?

This is a known issue in the app's code. The sample file has 945 albums, and the Home tab shows 944. All other tabs use the full data. Developers can read the details in the [Function reference](dev/functions.md#home-functions).

## Why does the app take a long time to open?

The host puts the app to sleep when nobody uses it. The first visit can take up to 30 seconds. Wait for the tabs to appear.

## Can I add my own albums?

Changes to the hosted app are for the developer only. To use your own lists, run a copy of the app on your computer. See [Tutorial: Run the app with your own data](dev/run-with-your-data.md).

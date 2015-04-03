# Scraping the Wigle.net Database

Below are miscellaneous notes and various findings from attempts to batch download data from [Wigle.net](https://wigle.net). The website has an undocumented and unsupported API that allows registered users to query their database using an HTTP/REST style api and receive JSON results. Results seem to be limited per day/per search (haven't quite figured this out yet).

A somewhat out of date (although potentially fully functional) API Wigle.net reference exists here:
<https://wigle.net/phpbb/viewtopic.php?t=1376>

JIGLE (A Java Wigle.net client) is available for download from this page:
<https://wigle.net/tools>

There has been significant discussion of using JIGLE to batch download data here:
<https://wigle.net/phpbb/viewtopic.php?t=1376>

The above method is fairly "janky", however I have successfully used TomThumbUK's method to use the .auto cache file to download results as CSV although I have not found that method to be completely reproducible (although it may be worth another look) and features a 10,000 result limit as mentioned in the forum post above..

[A quick GitHub search](https://github.com/search?utf8=%E2%9C%93&q=wigle.net) reveals various recent (and ancient) attempts to do exactly what we want to do, so perhaps a scrutinizing look into these is in order. When reading code, note that the <https://wigle.net/api/v1/jsonSearch> URL that Wigle.net's search page is a different URL than the API reference/JIGLE seem to use (which is <http://WiGLE.net/gpsopen/gps/GPSDB/confirmquery>) and most likely has different limits (I've found 5,000 results to be the max).

[Here is a small batch download](http://brannondorsey.com/files/wigle_networks_1-5000.json) (14MB) I scraped using a custom nodejs scraper tool I whipped out that is similar to [wigle.js](https://github.com/brutalhonesty/wigle.js) or [wigle-api](https://github.com/nfvs/wigle-api). This data was downloaded an combined from <https://wigle.net/api/v1/jsonSearch>.


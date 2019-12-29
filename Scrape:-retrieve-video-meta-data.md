Scrape is the action of retrieving video meta data relying on two web services: thetvdb.com and tmdb.com.

In the code ShowScraper2.java and MovieScraper2.java are performing this task based on the filename analysed after a preprocessing that performs a cleaning rejecting known bad text patterns.

This cleaning process is performed here src/com/archos/mediascraper/preprocess/MovieDefaultMatcher.java 
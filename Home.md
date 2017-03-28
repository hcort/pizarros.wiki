# Download tool for the Radio3 podcasts
This tool starts crawling the podcast webpage, scraping all the links to the mp3 files and stores them in a MongoDB database.
* [Crawler](../wiki/crawling)
* [Mongo DB](../wiki/mongodb)
* [ID3 tags](../wiki/ID3-Tags)

# To do
* Duplicate control in MongoDB
* [Binary Encoding](http://api.mongodb.com/python/current/examples/custom_type.html) for MongoDB
* Multithreaded download
* Better exception handling
* Update function: remember the last time the program crawled a podcast and only try to scrape the links until that date

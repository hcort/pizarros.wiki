# Mongo DB

See [pizarros.podcast.db.mongo.py](../blob/master/podcast/db/mongo.py)

I´m using a Mongo database, via [PyMongo](https://api.mongodb.com/python/current/) to store each of the entries scraped from the podcast index. These entries are defined in [pizarros.podcast.db.dbcommons.py](../blob/master/podcast/db/dbcommons.py) and each one contains:
* mp3_link: the URL to the mp3 file
* entry_date: date of broadcasting
* entry_title: the title of this particular program
* mp3_filename: the name I´m gonna use to store the mp3 file on my disk
* podcast_title: the title of the podcast, for example "Melodías Pizarras"
* podcast_code: the podcast identifier

Note that podcast_title and podcast_code hold the same value for all the programs of a particular podcast.

As I´m using a custom PodcastEntry class to store my data I´ll need two methods to do the PodcastEntry to JSON translation and back: `encode_PodcastEntry` and `decode_PodcastEntry`. Without this methods PyMongo can´t understand the format of my data. You can read more about this in the [Custom Type Example](http://api.mongodb.com/python/current/examples/custom_type.html) of the PyMongo documentation.

Another tricky part is specifying the proper JSON path when I want to do searches on some of the PodcastEntry fields

`    def get_entries(self, podcast_code: str):
        # important: specify the full json path to the field i want
        return self.collection.find({"PodcastEntry.podcast_code": podcast_code}).sort( "PodcastEntry.entry_date", pymongo.ASCENDING )`


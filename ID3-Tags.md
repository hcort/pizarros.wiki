# Writing ID3 tags

See [pizarros.podcast.dowloader.taghelper.py](../blob/master/podcast/downloader/taghelper.py)

First, I tried to write some simple metadata to each mp3 file:
* Title of each podcast entry
* Artist (the name of the podcast)
* Album (the name of the podcast)
* Date, when the program was broadcasted
I was doing this with [Pytag](http://pytag.readthedocs.io/en/latest/) (note: installing this requirement can be tricky on Windows). 

Each podcast has its own image file so I decided it would be nice to put this image into the ID3 tags so I can see it on my car´s display when I listened to the podcasts.

For this I used [Mutagen](https://mutagen.readthedocs.io/en/latest/), that offers several ways to work with the ID3 tags of Mp3 files: I had to add the image/cover art using an APIC tag and the rest of the tags using the EasyID3 interface.
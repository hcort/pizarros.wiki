# Crawling the episode list
See [pizarros.podcast.crawler.crawler.py](../blob/master/podcast/crawler/crawler.py)

I´m using [Requests](http://docs.python-requests.org/en/master/) to get each of the pages in the podcast index. Once I have the HTML data I parse it using [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/).

In the Radio 3 podcasts the URL patterns are very easy to do, as we can see the two fields we´re interested in:
`http://www.rtve.es/alacarta/interno/contenttable.shtml?pbq=%%PAGE_NUMBER%%&orderCriteria=DESC&modl=TOC&locale=es&pageSize=15&ctx=%%PODCAST_CODE%%&typeFilter=39816`
Where %%PAGE_NUMBER%% is the field we´ll use to iterate through each of the pages of the index and %%PODCAST_CODE%% is the number that identifies the podcast we want to download (I started with Melodías Pizarras, with code=22332).
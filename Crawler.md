### Required packages

1. [scrapy](http://scrapy.org/)
2. [BeautifulSoup](https://pypi.python.org/pypi/beautifulsoup4/4.4.0)

### AWS setup

1. Create a new EC2 instance with a dedicated role
2. Add EC2 and S3 full access to the role
3. ssh to the EC2 instance and install required packages
4. Create an S3 bucket to store crawled pages

### Crawling

1. Clone the repo into the EC2 instance and cd into crawler-src/crawler folder
2. Add configuration details into a json file (config.json)
3. run the command 'nohup scrapy crawl gen-crawler -s JOBDIR=jobs/<job name> -a config=\<config file\> > jobs/std.out 2> jobs/std.err < /dev/null &' to start the crawling process in the background
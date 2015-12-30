# How to use the Robots.txt parser class
First, create a new class instance and define what userAgent you'll be using
````
require_once('source/robotstxtparser.php');
$parser = new RobotsTxtParser(file_get_contents('http://example.com/robots.txt'));

$useragent = 'GoogleBot';
````
#### HTTP status code
If you know the HTTP status code of the robots.txt file, input it here, otherwise simply skip it.
````
$parser->setHttpStatusCode(200);
````
#### Check if we're allowed in
````
if ($parser->isAllowed('/', $useragent)) {
	// Crawl of the frontpage is Allowed
	// Do something
}
````
````
if ($parser->isDisallowed('/path/to/page.html', $useragent)) {
	// Crawl of /path/to/page.html is Disallowed
	// Do something
}
````
#### Sitemaps
Get all sitemaps (if any exists)
````
$array = $parser->getSitemaps();
````
## Advanced features
#### Crawl-delay
This is recommended for high-traffic crawlers
````
$delay = $parser->getDelay($useragent);
````
Simple usage example
````
if ($parser->getDelay($useragent) > 0) {
	// The host doesn't want crawling more often than once every X second
	usleep($parser->getDelay($useragent) * 1000000);
	// Tip: you probably want to log the timestamp of last crawl
	// then you'll know if you even have to sleep or not.
}
````
Also, if you want to get the delay specified in a unofficial directive, for example ```` Cache-delay ````, here is how:
````
$delay = $parser->getDelay($useragent, 'cache-delay');
````
#### Export rules
If you ever want to export the rules as an array, here is how:
````
// Rules for all userAgents
$rules = $parser->getRules();
````
````
// Rules for a specific useragent
$rules = $parser->getRules($useragent);
````
#### Export the robots.txt content
````
$content = $parser->getContent();
````
## Get started with this sample code
Copy paste this, and you have everything you'll need to get started
````
require_once('source/robotstxtparser.php');
$parser = new RobotsTxtParser(file_get_contents('http://example.com/robots.txt'));

$useragent = 'MySimpleBot';

if ($parser->isAllowed('/', $useragent)) {
	// Crawl of the frontpage is Allowed.
}
// or
if ($parser->isDisallowed('/path/to/page.html', $useragent)) {
	// Crawl of /path/to/page.html is Disallowed
}
````
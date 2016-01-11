# How to use the Robots.txt parser class
First, create a new class instance and define what userAgent you'll be using. (required)
````php
require_once('source/robotstxtparser.php');
$parser = new RobotsTxtParser(file_get_contents('http://example.com/robots.txt'));

$useragent = 'GoogleBot';
````
#### HTTP status code
If you know the HTTP status code of the robots.txt file, input it here, otherwise simply skip it.
````php
$parser->setHttpStatusCode(200);
````
#### Check if we're allowed in
````php
if ($parser->isAllowed('/', $useragent)) {
	// Crawl of the frontpage is Allowed
	// Do something
}
````
````php
if ($parser->isDisallowed('/path/to/page.html', $useragent)) {
	// Crawl of /path/to/page.html is Disallowed
	// Do something
}
````
#### Sitemaps
Export all sitemap URLs to an array (if any)
````php
$array = $parser->getSitemaps();
````
More info: https://en.wikipedia.org/wiki/Sitemaps
## Advanced features
#### Crawl-delay
This is highly recommended for high-traffic crawlers
````php
$delay = $parser->getDelay($useragent);
````
Simplified usage example
````php
if ($parser->getDelay($useragent) > 0) {
	// The host doesn't want crawling more often than once every X second
	usleep($parser->getDelay($useragent) * 1000000);
	// Tip: you probably want to log the timestamp of the last crawl
	// then you'll know if you even have to sleep or not.
}
````
Also, if you want to get the delay specified in a unofficial directive, for example ```` Cache-delay ````, here is how:
````php
$delay = $parser->getDelay($useragent, 'cache-delay');
````
#### Host directive
Some webpages has mirrors, to deal with them, you'll probably want to use the Host directive (where available). That way you can make sure you crawl the host only, while ignoring any duplicate content.
````php
$mainHost = $parser->getHost();
````
#### Export rules
If you ever want to export the rules as an array, here is how:
````php
// Rules for all userAgents
$rules = $parser->getRules();
````
````php
// Rules for a specific useragent
$rules = $parser->getRules($useragent);
````
#### Export the robots.txt content
````php
$content = $parser->getContent();
````
#### Troubleshooting for developers
In case you discover any problems, or simply need to validate the result of the statements, just activate Validation mode. It is made for testing purposes only, and is generally not needed, unless you're making changes or testing some unstable code.
````php
$parser->enterValidationMode(true);
````
## Get started with this sample code
Copy paste this, and you have everything you'll need to get started
````php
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
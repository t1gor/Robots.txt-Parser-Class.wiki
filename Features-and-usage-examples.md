### Get started using this sample code:
````php
require_once('vendor/autoload.php');

$parser = new RobotsTxtParser(file_get_contents('http://example.com/robots.txt'));
$parser->setUserAgent('MySimpleBot');

if ($parser->isAllowed('/')) {
	// Crawl of the frontpage is Allowed.
}
// or
if ($parser->isDisallowed('/path/to/page.html')) {
	// Crawl of /path/to/page.html is Disallowed
}
````
# All in one
### One check to master them all.
All you need is ````checkURLs````.
````php
$multi = $parser->checkURLs($urlArray, $userAgent);

// Returns an array with the following:
$multi[$url]['signal'] //string: 'allow'|'disallow'|'duplicate'
$multi[$url]['allow'] //bool: true|false
$multi[$url]['disallow'] //bool: true|false
$multi[$url]['duplicate'] //bool: true|false 
$multi[$url]['crawl-delay'] //int|float
$multi[$url]['cache-delay'] //int|float
````
You may then do this simple trick:
````php
switch ($multi[$url]['signal']) {
	case 'allow':
		// Allowed in
		break;
	case 'duplicate':
		// Is duplicate, but still allowed in
		break;
	case 'disallow':
		// Not allowed in
}
$multi[$url][''] //: 
````
### Get the details for this host
This can be done using ````getDetails````
````php
$details = $this->getDetails($userAgent)

// Returns an array with the following:
$details['user-agent'] //string - The closest matching User-Agent from the robots.txt file.
$details['crawl-delay'] //int|float
$details['cache-delay'] //int|float
$details['host'] //string
$details['sitemap'] //array
$details['clean-param'] //array
$details['http-status-code'] //int
````
# Basic features
### HTTP status code
If you know the HTTP status code of the robots.txt file, input it here, otherwise simply skip it.
````php
$parser->setHttpStatusCode(200);
````
### Check if we're allowed in
````php
if ($parser->isAllowed('/')) {
	// Crawl of the frontpage is Allowed
	// Do something
}
````
````php
if ($parser->isDisallowed('/path/to/page.html')) {
	// Crawl of /path/to/page.html is Disallowed
	// Do something
}
````
### Sitemaps
Export all sitemap URLs to an array (if any). [Learn more](https://en.wikipedia.org/wiki/Sitemaps).
````php
$array = $parser->getSitemaps();
````
# Advanced features
### Crawl-delay
This is highly recommended for high-traffic crawlers
````php
$delay = $parser->getDelay();
````
Simplified usage example
````php
if ($parser->getDelay() > 0) {
	// The host doesn't want crawling more often than once every X second
	usleep($parser->getDelay() * 1000000);
	// Tip: you probably want to log the timestamp of the last crawl
	// then you'll know if you even have to sleep or not.
}
````
### Host directive
Some webpages has mirrors, to deal with them, you'll probably want to use the Host directive (where available). That way you can make sure you crawl the host only, while ignoring any duplicate content.
````php
$mainHost = $parser->getHost();
````
### Clean-Param directive
Export an array of dynamic parameters that do not affect the content (e.g. identifiers of sessions, users, referrers etc.). [Learn more](https://yandex.com/support/webmaster/controlling-robot/robots-txt.xml#clean-param)
````php
$cleanParam = $parser->cleanParam();
````
You can then parse it using:
`````php
foreach ($cleanParam as $path => $paramArray) {
	foreach ($paramArray as $param) {
		// $param - URL parameter
		// $path - URL path prefix
	}
}
````
### Export rules
If you ever want to export the rules as an array, here is how:
````php
// Rules for all userAgents
$rules = $parser->getRules();
````
````php
// Rules for a specific useragent
$rules = $parser->getRules('mySimpleBot');
````
### Export the robots.txt content
````php
$content = $parser->getContent();
````
### Get the log
````php
$log = $parser->getLog();
````
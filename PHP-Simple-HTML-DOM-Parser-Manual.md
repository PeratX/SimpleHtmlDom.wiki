Quick Start
============
Get HTML elements
-------------------
```php
// Create DOM from URL or file
$html = SimpleHtmlDom::initDomFromFile('http://www.google.com/');

// Find all images 
foreach($html->find('img') as $element) 
       Logger::info($element->src);

// Find all links 
foreach($html->find('a') as $element) 
       Logger::info($element->href);
```

Modify HTML elements
--------------------
```php
// Create DOM from string
$html = SimpleHtmlDom::initDomFromString('<div id="hello">Hello</div><div id="world">World</div>');

$html->find('div', 1)->class = 'bar';

$html->find('div[id=hello]', 0)->innerText = 'foo';

Logger::info($html); // Output: <div id="hello">foo</div><div id="world" class="bar">World</div>
```

Extract contents from HTML
--------------------
```php
// Dump contents (without tags) from HTML
Logger::info(SimpleHtmlDom::initDomFromFile('http://www.google.com/')->plaintext); 
```

Scraping Slashdot!
--------------------
```php
// Create DOM from URL
$html = SimpleHtmlDom::initDomFromFile('http://slashdot.org/');

// Find all article blocks
foreach($html->find('div.article') as $article) {
    $item['title']     = $article->find('div.title', 0)->plaintext;
    $item['intro']    = $article->find('div.intro', 0)->plaintext;
    $item['details'] = $article->find('div.details', 0)->plaintext;
    $articles[] = $item;
}

print_r($articles);
```

How to create HTML DOM object?
============
Quick way
--------------------
```php
// Create a DOM object from a string
$html = SimpleHtmlDom::initDomFromString('<html><body>Hello!</body></html>');

// Create a DOM object from a URL
$html = SimpleHtmlDom::initDomFromFile('http://www.google.com/');

// Create a DOM object from a HTML file
$html = SimpleHtmlDom::initDomFromFile('test.htm');
```

Object-oriented way
--------------------
```php
// Create a DOM object
$html = new SimpleHtmlDom();

// Load HTML from a string
$html->load('<html><body>Hello!</body></html>');

// Load HTML from a URL 
$html->loadFile('http://www.google.com/');

// Load HTML from a HTML file 
$html->loadFile('test.htm');
```

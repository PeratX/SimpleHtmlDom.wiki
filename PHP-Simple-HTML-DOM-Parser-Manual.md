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
       Logger::info(echo $element->href);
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

Scraping Slashdot!
--------------------

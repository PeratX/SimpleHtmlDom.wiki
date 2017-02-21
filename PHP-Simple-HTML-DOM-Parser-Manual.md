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
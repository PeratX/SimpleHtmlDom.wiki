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

How to find HTML elements?
============
Basics
--------------------
```php
// Find all anchors, returns a array of element objects
$ret = $html->find('a');

// Find (N)th anchor, returns element object or null if not found (zero based)
$ret = $html->find('a', 0);

// Find lastest anchor, returns element object or null if not found (zero based)
$ret = $html->find('a', -1); 

// Find all <div> with the id attribute
$ret = $html->find('div[id]');

// Find all <div> which attribute id=foo
$ret = $html->find('div[id=foo]'); 
```

Advanced
--------------------
```php
// Find all element which id=foo
$ret = $html->find('#foo');

// Find all element which class=foo
$ret = $html->find('.foo');

// Find all element has attribute id
$ret = $html->find('*[id]'); 

// Find all anchors and images 
$ret = $html->find('a, img'); 

// Find all anchors and images with the "title" attribute
$ret = $html->find('a[title], img[title]');
```

Descendant selectors
--------------------
```php
// Find all <li> in <ul> 
$es = $html->find('ul li');

// Find Nested <div> tags
$es = $html->find('div div div'); 

// Find all <td> in <table> which class=hello 
$es = $html->find('table.hello td');

// Find all td tags with attribite align=center in table tags 
$es = $html->find(''table td[align=center]');
```

Nested selectors
--------------------
```php
// Find all <li> in <ul> 
foreach($html->find('ul') as $ul) 
{
       foreach($ul->find('li') as $li) 
       {
             // do something...
       }
}

// Find first <li> in first <ul> 
$e = $html->find('ul', 0)->find('li', 0);
```

Attribute Filters
--------------------
Supports these operators in attribute selectors:

|Filter|Description|
| ------------- | -----:|
|[attribute]|Matches elements that have the specified attribute.|
|[!attribute]|Matches elements that don't have the specified attribute.|
|[attribute=value]|Matches elements that have the specified attribute with a certain value.|
|[attribute!=value]|Matches elements that don't have the specified attribute with a certain value.|
|[attribute^=value]|Matches elements that have the specified attribute and it starts with a certain value.|
|[attribute$=value]|Matches elements that have the specified attribute and it ends with a certain value.|
|[attribute*=value]|Matches elements that have the specified attribute and it contains a certain value.|

Text & Comments
--------------------
```php
// Find all text blocks 
$es = $html->find('text');

// Find all comment (<!--...-->) blocks 
$es = $html->find('comment');
```

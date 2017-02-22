API Reference
==============
Helper functions
------------------
|Type|Name|Description|
| ---- | :-- | :--- |
|object|SimpleHtmlDom::initDomFromString(string $content)|Creates a DOM object from a string.|
|object|SimpleHtmlDom::initDomFromFile(string $filename)|Creates a DOM object from a file or a URL.|

DOM methods & properties
------------------
|Type|Name|Description|
| ---- | :-- | :--- |
|void|__construct(string $filename)|Constructor, set the filename parameter will automatically load the contents, either text or file/url.|
|string|plaintext|Returns the contents extracted from HTML.|
|void|clear()|Clean up memory.|
|void|load(string $content)|Load contents from a string.|
|string|save([string $filename])|Dumps the internal DOM tree back into a string. If the $filename is set, result string will save to file.|
|void|loadFile(string $filename)|Load contents from a from a file or a URL.|
|void|setCallback(callable $callable)|Set a callback function.|
|mixed|find(string $selector[, int $index])|Find elements by the CSS selector. Returns the Nth element object if index is set, otherwise return an array of object.|

Element methods & properties 
------------------
|Type|Name|Description|
| ---- | :-- | :--- |
|string|[attribute]|Read or write element's attribure value.|
|string|tag|Read or write the tag name of element.|
|string|outerText|Read or write the outer HTML text of element.|
|string|innerText|Read or write the inner HTML text of element.|
|string|plaintext|Read or write the plain text of element.|
|mixed|find(string $selector[, int $index])|Find children by the CSS selector. Returns the Nth element object if index is set, otherwise, return an array of object.|

DOM traversing
------------------
|Type|Name|Description|
| ---- | :-- | :--- |
|mixed|$e->children([int $index])|Returns the Nth child object if index is set, otherwise return an array of children.|
|SimpleHtmlDomNode|$e->parent()|Returns the parent of element.|
|SimpleHtmlDomNode|$e->firstChild()|Returns the first child of element, or null if not found.|
|SimpleHtmlDomNode|$e->lastChild()|Returns the last child of element, or null if not found.|
|SimpleHtmlDomNode|$e->nextSibling()|Returns the next sibling of element, or null if not found.|
|SimpleHtmlDomNode|$e->prevSibling()|Returns the previous sibling of element, or null if not found.|
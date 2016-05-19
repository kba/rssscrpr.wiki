For several options in rssscrpr you need to specify an XPath.
An XPath is comparable to a file path for a document in your
file system. The result of an XPath to a given website consists
of several HTML elements matching the specify (path) condition.

## All images, bullet points, links

You can specify an XPath containing all HTML elements of some type
by indicating the corresponding tag name.

Example 1: All images of the website
```xml
//img
```

Example 2: All bullet points of the website
```xml
//li
```

Example 3: All links of the website
```xml
//a
```

Here the XPath starts always with a double backslash,
which indicates that the elements can be anywhere on
the website (and they don't have to come after some other
element in the DOM).

## The element specified by an id

```xml
//*[@id="1234"]
```

or

```xml
//div[@id="1234"]
```

provided that the element looks like `<div id="1234">...</div>`.
For a different HTML-tag we also have to adjust the XPath accordingly,
or as shown first alternatively, don't specify the tag name at all
and use the asterisk as a placeholder.
Normally the `id` should be unique across an website and therefore
the result of the XPath should just be a single element.

## All elements containing a class

```xml
//*[contains(@class, "important")]
```

...

## Hierarchical buildings of XPath

The HTML document is structured hierarchically, e.g. all normal
text is inside the `body` and a bullet point is nested inside a list.
We can use these structure to include/exclude some elements from
the XPath

Example: Matching all links which are inside a bullet point `li`:
```xml
//li//a
```

Example: Matching all links which hierarchically directly after
bullet point `li`:
```xml
//li/a
```

Example: Matching all links which hierarchically directly after
bullet point `li` of class `article` which must lie inside the
`div` with `id` equals to `results`:
```xml
//div[@id="results"]//li[contains(@class, "article")]/a
```

## How to

If you would like to come up with an XPath you can try to
look at the page source of the website. Most browser let you
also inspect an element after clicking on that.

Moreover, the bookmarklet SelectorGadget might be handy for
visually determine some XPath (we don't deal with CSS path):
http://selectorgadget.com/
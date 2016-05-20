For several options in rssscrpr you need to specify an XPath.
Especially in the **XPathScraper** you have to specify different
XPaths which will determine the different data elements in your RSS-Feed.
An [XPath](https://en.wikipedia.org/wiki/XPath) is comparable to a file path for a document in your
file system. The result of an XPath to a given website consists
of several HTML elements matching the specify (path) condition.

# How to

If you would like to come up with an XPath you can try to
look at the page source of the website. Most browser let you
also inspect an element as part of the HTML strucutre, e.g.
in Firefox the [Inspect Element](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector/How_to/Select_an_element) option in the context menue.

Moreover, the bookmarklet SelectorGadget might be handy for
visually determine some XPath (we don't deal with CSS path):
http://selectorgadget.com/

# More insights about XPath

## Start of an XPath

A XPath can start at the root element `/` or somewhere not necessarily
at the root element `//`. Moreover, we can define an XPath relative
to the actual position with `./` for directly following elements
and with `.//` for following elements not necessarily directly
following.

## All of a type

You can specify an XPath containing all HTML elements of some type
by indicating the corresponding tag name.

Example: All links of the website
```xml
//a
```

Similarly, `//img` is an XPath for all images and `//li` is an 
XPath for all bullet points on a website. Moreover, the asterisk
is a placeholder for every tag and therefore `//*` is an XPath
for everything.

Here the XPath starts always with a double backslash,
which indicates that the elements can be anywhere on
the website (and they don't have to come after some other
element in the [DOM](https://de.wikipedia.org/wiki/Document_Object_Model)).


## Hierarchies

The HTML document is structured hierarchically, e.g. all normal
text is inside the `body`, a bullet point is nested inside a list,
and `td` is inside `tr`which is inside a `table` element.
We can use these structure to include/exclude some elements from
the XPath

Example: Matching all links which are inside a bullet point `li`:
```xml
//li//a
```

The double backslash means that the link element `a` can be at any
position after the bullet point `li`. If we would just write 
`//li/a` then the link element `a` needs to come hierarchically
directly after the bullet point `li`.

It is possible to extent such a chain, e.g. `//div//li//table/tr/td//a`
represents all links inside a table cell `td` directly after a `tr`
directly after a `table` inside a bullet point `li` inside a `div`.


## Attributes

An HTML element contains different attributes which can be addressed
in a XPath by its name preceded by `@`, e.g. the title attribute
would be `@title`, or the url in a link is saved in the attribute `@href`.

Example: The url of any link node
```xml
//a/@href
```

## Conditions

We can limit the elements matching an XPath by a condition, which
will be written in square brackets `[...]`. We can condition on
some attribute or some child elements.

### Identifyer `id`

Normally the `id` should be unique across an website and therefore
the result of the XPath should just be a single element, e.g. XPath
for the element with `id` equals `1234`:

```xml
//*[@id="1234"]
```

### Classes

It is normally a good idea to use classes to build an XPath
because they are more robust than a complicated nested list
of tags. Nice websites will provide with semantically meaningful
classes.

Example: all elements of the class `important`
```xml
//*[contains(@class, "important")]
```


Example: Matching all links which hierarchically directly after
bullet point `li` of class `article` which must lie inside the
`div` with `id` equals to `results`:
```xml
//div[@id="results"]//li[contains(@class, "article")]/a
```
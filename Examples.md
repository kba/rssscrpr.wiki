## Website to RSS

### Image feed from WikiCommons
   * Website: https://commons.wikimedia.org/wiki/Canis_lupus
   * XPathScraper
     * xpathItem: `//img`
     * xpathTitle: `./@alt`
     * xpathLink: `./@src`
     * xpathDescription: `..`
     * feedTitle: `Hunde`
   * CachingHttpFetcher
   * HtmlParser
![image-feed](https://cloud.githubusercontent.com/assets/5199995/15255644/95b77086-193d-11e6-8916-36f7da8dc6c4.png)


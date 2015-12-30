## Roadmap

### Future features
- Full specification support ([wiki](https://github.com/t1gor/Robots.txt-Parser-Class/wiki/Specification-overview))
  - ````X-Robots-Tag```` HTTP header
  - ````<META>```` tags
  - ````<noindex>```` tags
  - Attribute ````rel="nofollow"```` of the ````<a>```` tag
  - ````Clean-param```` directive
- Robots.txt fetcher
  - Provide the full URL to check
    - Follow any redirects in case of different hosts
  - Using cURL or GuzzleHttp
  - Enhanced encoding detector and converter
- Caching system
  - Keep the robots.txt files for up to 24 hours
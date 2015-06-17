The Network Status Map APIs (NetStatMap APIs) are simply URLs to the web pages where the various reports can be found. The NetStatMap APIs provide services like "list all the reports available for the month of 2015-02" or "give me all report data for region XYZ's DSL for the last 4 months." 

NetStatMap APIs are simply for high level report info. The APIs are available in both JSON and HTML/XML, designed to be served up over HTTP. This is not low-level stuff like with the NDT test protocol and APIs, where actual IP packets are being crafted via WebSockets APIs. These NetStatMap APIs are the APIs where the reports can be found, not actual tests performed. 

The NetStatMap APIs are simply the programmatic mechanism by which reports are generated. Say there were laws requiring certain levels of network quality. The NetStatMap APIs can be used to generate the report for monitoring compliance with (not yet) said laws.

## seanette: the client ref impl
The web page widget part of the SEANetMap project is called [[seanette]], which is an HTML-embeddable client-site only JavaScript app/widget. [[seanette]] is a JavaScript [SPA](http://en.wikipedia.org/wiki/Single-page_application) client which populates its UI using data it gets from the Broadband Status APIs. So, seanette can be seen as the reference implementation client for these APIs.

## Naming
- ("Net Quality" might be worth considering. "Stat" is now "Quality" can be a report over time.)
- **"SEANetMap APIs"** is completely not self-descriptive to anyone except developers reading this wiki. So it does not make for a good name for anyone else outside the project.
- **"Broadband Status APIs"** was adopted in 2015-06. That was much better than what went before, but feedback was that "broadband" is just a silly marketing term. That is it but marketing has its purposes. 
- **"NetStatMap APIs"** or such might be the next step, the idea being that this projects domain will always be network status, rendered on maps. (Note as of this writing in 2015-06, SEANetMap is only doing physical mapping. There is not yet any logical network views. When Brett Miller's work gets added into the mix we will have both covered.)
- Any suggestions are welcome (just add them right here in this wiki)

## Requirements
- The APIs should address network maps both physical and logical (e.g. by IP address)
- The APIs should be expressible in JSON, XML, and HTML.
- The APIs should be federatable. If, say, Seattle and Portland both deploy separately, the info should be mergable 
- The APIs should be applicable to any global political boundaries.
- The URLs in the APIs should be human readable, such that non-technical reader could quickly get an idea of what information is being provided by the APIs.

## Web app APIs 
Depending on what HTTP Accepts headers a client sends while requesting a report will determine the format of the information. The default (no header) is html for a browser, which will also spin up the SPA if the pages is being read by a browsers. If it is being read by a crawling spider then the spider will simply traverse all the links in the HTML pages (read: HATEOS for SEO) and be able to index the info in the site. 

If the client Accepts: JSON then JSON is returned. (**This has to be implemented in a HTTP cache friend fashion** So, using the same URLs for JSON and XML docs might not be the wisest choice. Have to check into how well caches are behaving these days.)

The HTML pages are generated from the Broadband Status APIs, specifically the XML output version of APIs.

## API written HATEOAS style
The APIs have a dual-rendering HATEOAS structure. 
- `dual-rendering` means the APIs are served over HTTP as both JSON and XML. Both renderings are complete, separate mirrors of each other (no half-JSON/half-XML intermixing) i.e. they are simply 2 serialized renderings of the same abstract data model.
- `HATEOAS` means the the full map of all information publicly available in a SEANetMap server can be navigated by traversing links between the full set of public URLs. (This is implemented in a HTTP cache friendly fashion.)

## Specific APIs
[This is just a whiteboard capture of early ideas. Nothing solid about the URLs, just exploring what needs to be explored.]

- netstatmap/v1
  - by-map
  - by-provider
  - by-site
    - site-basket (useful for detecting patterns across a site or group of site)
  
### Examples
All of Seattle, by City Council District, for June of 2015:
```
netstatmap/v1/by-map/seattle-city-council-2015/2015/06
```

All of Seattle, by US Census block group, for June 2nd, 2015, 5pm to 6pm:
```
netstatmap/v1/by-map/seattle-2010-us-census-block-groups/2015/06/02/1700
```


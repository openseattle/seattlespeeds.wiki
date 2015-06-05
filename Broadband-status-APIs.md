The Broadband Status APIs are simply URLs to the web pages where the various reports can be found. The Broadband Status APIs provide services like "list all the reports available for the month of 2015-02" or "give me all report data for region XYZ's DSL for the last 4 months." 

Broadband Status APIs are simply for high level report info. The APIs are available in both JSON and HTML/XML, designed to be served up over HTTP. This is not low-level stuff like with the NDT test protocol APIs, where actual IP packets are being crafted via WebSockets APIs. These Broadband Status APIs are the APIs where the reports can be found, not actual tests performed. 

## Naming
- "SEANetMap APIs" is completely not self-descriptive to anyone except developers reading this wiki. So it does not make for a good name for anyone else outside the project.
- In 2015-06, we moved to "Broadband Status APIs". That was much better than what went before, but feedback was that "broadband" is just a silly marketing term. That is it but marketing has its purposes. So naming will probably move on to something like "NetStatMap APIs", the idea being that this projects domain will always be network status, rendered on maps. (Note as of this writing in 2015-06, SEANetMap is only doing physical mapping. There is not yet any logical network views. When Brett Miller's work gets added into the mix we will have both covered.)
- Any suggestions are welcome (just add them right here in this wiki)

## Web app APIs 
Depending on what HTTP Accepts headers a client sends while requesting a report will determine the format of the information. The default (no header) is html for a browser, which will also spin up the SPA if the pages is being read by a browsers. If it is being read by a crawling spider then the spider will simply traverse all the links in the HTML pages (read: HATEOS for SEO) and be able to index the info in the site. 

If the client Accepts: JSON then JSON is returned. (**This has to be implemented in a HTTP cache friend fashion**)

The HTML pages are generated from the Broadband Status APIs, specifically the XML output version of APIs.

## API written HATEOAS style
The APIs have a dual-rendering HATEOAS structure. 
- `dual-rendering` means the APIs are served over HTTP as both JSON and XML. Both renderings are complete, separate mirrors of each other (no half-JSON/half-XML intermixing) i.e. they are simply 2 serialized renderings of the same abstract data model.
- `HATEOAS` means the the full map of all information publicly available in a SEANetMap server can be navigated by traversing links between the full set of public URLs. (This is implemented in a HTTP cache friendly fashion.)

## seanette: the client widget (is a SPA)
The web page widget part of the SEANetMap project is called [[seanette]], which is an HTML-embeddable client-site only JavaScript app/widget. It can be deployed by itself and does not require any server integration. [[seanette]] can be seen almost as a sub-project of SEANetMap.

[[seanette]] is a JavaScript [SPA](http://en.wikipedia.org/wiki/Single-page_application) client which populates its UI using data it gets from the Broadband Status APIs. 

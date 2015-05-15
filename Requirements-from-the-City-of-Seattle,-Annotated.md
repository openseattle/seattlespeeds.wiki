# The City of Seattle's Requirements, annotated with feedback
On 2015-05-05, the City of Seattle published their requirements document. The document was published by email as a Word document (DOCX file) which was as faithfully as possible converted to GFM here in the wiki at:  [[Requirements from the City of Seattle]].

# Purpose of this document
This page server two purposes:  
1: Each requirement gets a unique ID number and URL (hover over any requirement's title to make a copyable URL icon appear to the left of the title). This will prove useful when individual requirements are being referenced in the code, wiki, and issues.  
  
2: Each requirement can be commented on within this document without modifying the original requirements document

(Out of band, meta-commentary on this feedback process might be most appropriately made in [Issue #23](https://github.com/codeforseattle/seanetmap/issues/23), although anyone with any in-band comments should just go ahead and leave them here in this wiki page.)

# List of requirements
This is a quick jump index of the requirements
- [CityReq1 (User submits their broadband experience)](#cityreq1-user-submits-their-broadband-experience)
  - [CityReq1.1 (Auto-populated elements)](#cityreq11-auto-populated-elements)
  -  [CityReq1.2 (End-user populated elements (opt-in))](#cityreq12-end-user-populated-elements-opt-in)
- [CityReq2 (Data is summarized by census tract)](#cityreq2-data-is-summarized-by-census-tract)
  - [CityReq2.1](#cityreq21) Sample size must be > 4 (privacy concerns)
  - [CityReq2.2](#cityreq22) Traffic light color scheme indicates net quality
- [CityReq3 (User views the broadband map)](#cityreq3-user-views-the-broadband-map)
  - [CityReq3.1](#cityreq31) Traffic light colored choropleth on political boundaries
  - [CityReq3.2](#cityreq32) Explore stats and provider options, given an area
  - [CityReq3.3](#cityreq33) City-level summary charts

# The City's Requirements, Annotated
## Goal
Quoting the original document:  
>To have a dynamic map showing real-world broadband experiences across the city, and allow the public to contribute their broadband experience using proven tools.

## Purpose
Quoting the original document:  
>To illustrate progress toward the Mayor’s goal of competitive, equal, and affordable broadband service that approaches a rapidly evolving gigabit standard.

## Requirements
### CityReq1 (User submits their broadband experience)
>User accesses a website where a proven tool is used to assess key elements of the user’s broadband speed. 

M-Lab technology and servers are clearly what will be used to fit the bill for "proven tool."  

Just to be explicit, the JavaScript NDT client is rather new so it is hard to call it "proven." It seems it is a new feature of NDT 3.7.0 which just [release on 2015-05-01](https://lists.internet2.edu/sympa/arc/ndt-dev/2015-05/msg00004.html): "Adds a WebSockets-based client, allowing modern web browsers to perform NDT tests without requiring the use of any plugins." 

Nonetheless, it seems to be performing its core task well enough, although we have found [a CPU hogging flaw](https://github.com/codeforseattle/seanetmap/issues/21) but that should be fixable soon enough, M-Labs in on it if they have not already fixed it (we have not folded in their latest code).

>Elements include: 

#### CityReq1.1 (Auto-populated elements)
>- Upload and download speed
- Latency
- Time of day
- Location
- Service provider, as determined by IP address lookup
- Device used, as determined by broswer/header (e.g. computer, mobile device)

- Upload-speed, download-speed, and latency are all properties of the NDT test that are collected by M-Lab so that is already taken care of for us. 
- Time of day is also collected by M-Lab (`log_time`).
- Location as well is recorded by M-Lab (`client_geolocation*`) although there may be issues of resolution. In the 2015-04-19 meeting M-Lab mentioned that they intentionally do not collect PII. It may be that we might wish to collect location at a higher resolution. Additionally, if the user allows (it is a browser permissions thing, not directly under the control of the client app) then we can collect their geolocation as provided by HTML5 APIs. This is being tracked in [Issue #5](https://github.com/codeforseattle/seanetmap/issues/5).
- Mapping IPAddr to service provider should be trivial. NodeJS already has a high performance module, [`node-maxmind`](https://github.com/runk/node-maxmind) that does that as a one-liner.
- Client device spec: looks like M-Lab collects this data (`connection_spec.client_browser`, `connection_spec.client_os`, etc.) but the fields are marked as optional. This will require some investigation.

#### CityReq1.2 (End-user populated elements (opt-in))
>- Location type (e.g. residence, business, public space)
- Connection type (Cable, DSL, Fiber, Cellular, Other, Unknown)
- Advertised speeds, if known
- Cost of service, if known

All of CityReq1.2 will have to be new UI and data stored in a server which is not M-Lab. This is pretty bread-and-butter web-app stuff though: work that needs to be done but no surprises, on well trodden paths. This feels like it could be something that a UX person could add value to by making the process as pleasant as possible so that users actually fill in the form with minimal resentment. 

The most relevant existing issue for this is [#16: ISP dialog](https://github.com/codeforseattle/seanetmap/issues/16)

### CityReq2 (Data is summarized by census tract)
This is already being tracked in the issues:
- [Issue #1](https://github.com/codeforseattle/seanetmap/issues/1) Aggregate test results by political boundaries
- [Issue #9](https://github.com/codeforseattle/seanetmap/issues/9) Aggregate test results by US Census boundaries

Note, according to Will Suanders: "The state map aggregated at the census block level.  Tracts are larger than blocks, and both are readily available in GIS-world. If you want to aggregate, block level is probably preferable."

Emails of 2015-05-06 make it look like this will be "census block," modulo any privacy concerns that arise.

#### CityReq2.1
>For each census tract, data is aggregated to represent the broadband experience in the area
- A minimum of 5 responses is required for any data to be reported in a census tract

[`bq2geojson`](https://github.com/m-lab/bq2geojson) is the JavaScript NodeJS-base tool that M-Lab provided for making the GeoJSON hexbinned maps as can be seen in [the M-Lab prototype](http://files.opentechinstitute.org/~kinkade/bq2geojson/html/). (While I am referencing that map-based visualization, let me just point out that it is animatable i.e. there is a dimension of time -- a series of maps like frames in a movie. We have not addressed that aspect of the domain at all...)
 
If one peruses the prototype's page source, this can be found:
```JavaScript
// The minimum number of data points in any given hex cell for a cell to be
// considered statistically relevant.  These cells will either not be
// displayed or will be displayed with a different styling.
var min_data_points = 30;
```
So minimal thresholding is already in the code. We just need to set `min_data_points` to 5.

Currently, `bq2geojson` only aggregates by a regular hex grid. But Chris Ritzo was telling me about an exciting new feature being added to `bq2geojson` real soon if work on it has not already started: the ability to bin by arbitrary polygons. (This is being tracked as [Issue #24](https://github.com/codeforseattle/seanetmap/issues/24)). 

`bq2geojson` uses some new JavaScript tech that came out of Mapbox last fall, called [Turf](http://turfjs.org/). Turf can aggregate points in polygons, so I assume that is what Ritzo is referring to. What this means is that we will be able to easily feed `bq2geojson` arbitrary maps (in GeoJSON format) and it will bin/aggregate the data according to the GeoJSON polygons (read: the irregular shapes) in a map. For example, we will be able to feed `bq2geojson` census blocks, census tracks, Seattle City Council Districts, hex grids, Seattle neighborhoods, etc.

#### CityReq2.2
>Broadband experience is defined as the number of wired providers observed to offer high speed residential service in the tract. 
- Dark green. Two or more gigabit providers observed (Download speed > 900mbps)
- Light green. One or more providers observed (Download speed >900mbps)
- Light yellow. Two or more providers observed providing broadband (Download speed >20mpbs)
- Yellow. One or more providers observed providing broadband internet service (Download speed >20mbps)
- Light red. One or more providers observed providing internet service (Download speed >7mpbs)
- Red. No providers providing atleast 7mbps internet service.

Yes, please. The colors are currently horribly confusing, as well as aesthetically... suboptimal. This is already being tracked as [Issue #14](https://github.com/codeforseattle/seanetmap/issues/14), which I just update to refer back to here for the new color scheme.

### CityReq3 (User views the broadband map)
#### CityReq3.1
>Map shows an overlay of census tracts over the City, with each tract color-coded by the state of broadband experience in the tract as defined in the summary section.

We need these census tract maps. Will Saunders mentioned: "Tracts are larger than blocks, and both are readily available in GIS-world." I have noted the need to acquire these maps in [Issue #9](https://github.com/codeforseattle/seanetmap/issues/9).

#### CityReq3.2
>Users may click on a tract to see more detail for the area, including:
- Wireline providers available
- Average speed/latency by provider in the area
- Other insight into performance (e.g. performance by time of day)

[Issue #6](https://github.com/codeforseattle/seanetmap/issues/6) is where we are tracking the need for provider area maps.

For example, consider [Google's Video Quality Report](https://www.google.co.uk/get/videoqualityreport/) which can show a graph for CenturyLink performance in Seattle, broken down by time of day.

Also, note that this brings up the issue of charts and graphs. Most of the visualizations mentioned are map based. Charting is simply something that has not been addressed much and there is nothing in the code for implementing such at this time. Certainly charting is not exotic and charts provide clear value. [D3](http://d3js.org/) is clearly the technological basis that should be used for any charting in this project. Brett Miller's work already uses D3, as does the prototype net measurement tool from [M-Lab](http://files.opentechinstitute.org/~critzo/mlab/examples/ndt-javascript-client/examples/d3_circle/). We can hand-craft as needed although there are already excellent D3-based charting libraries, for example [C3](http://c3js.org/). The only caveat with regards to D3 is that some old browsers still limping around on the web cannot be supported, for example ie8 and less cannot handle D3. Such dinosaurs represent some single digit percentage of the current clients, which will asymptotically approach zero over the next few years.

#### CityReq3.3
>Map also provides a city-level summary of performance by provider
- Average speed/latency
- Performance by time of day
- Wired vs. wireless performance

These are simply more charts. Nothing exotic but more work items that need to be cranked through.
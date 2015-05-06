# Annotated feedback on the City of Seattle's Requirements
On 2015-05-05, the City of Seattle published their requirements document. The document was published by email as a Word document (DOCX file) which was as faithfully as possible converted to GFM here in the wiki at:  [[Requirements from the City of Seattle]].

This page server two purposes:  
1: Each requirement gets a unique ID number and URL (hover over any requirement's title to make a copyable URL icon appear to the left of the title). This will prove useful when individual requirements are being referenced in the code, wiki, and issues.  
  
2: Each requirement can be commented on within this document without modifying the original requirements document

## Goal
Quoting the original document:  
>To have a dynamic map showing real-world broadband experiences across the city, and allow the public to contribute their broadband experience using proven tools.

## Purpose
Quoting the original document:  
>To illustrate progress toward the Mayor’s goal of competitive, equal, and affordable broadband service that approaches a rapidly evolving gigabit standard.

## Requirements
### CityReq1 (User submits their broadband experience)
>User accesses a website where a proven tool is used to assess key elements of the user’s broadband speed. 

M-Lab servers are clearly what is being used as the "prove tool" and indeed it is. 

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
- Location as well is recorded by M-Lab (`client_geolocation*`) although there may be issues of resolution. In the 2015-04-19 meeting M-Lab mentioned that they intentionally do not collection PII. It may be that we might wish to collect location at a higher resolution. If the user allows (it is a browser thing, not under the client apps control) then we can collect their geolocation as provided by HTML5 APIs. This is already open as [issue #5](https://github.com/codeforseattle/seanetmap/issues/5).
- Mapping IPAddr to service provider should be trivial. NodeJS already has a high performance module, [`node-maxmind`](https://github.com/runk/node-maxmind) that does that as a one-liner.
- Client device spec: looks like M-Lab collects this data (`connection_spec.client_browser`, `connection_spec.client_os`, etc.) but the fields are marked as optional. This will require some investigation.

#### CityReq1.2 (End-user populated elements (opt-in))
>- Location type (e.g. residence, business, public space)
- Connection type (Cable, DSL, Fiber, Cellular, Other, Unknown)
- Advertised speeds, if known
- Cost of service, if known

All of CityReq1.2 will have to be new UI and data stored in a server which is not M-Labs. This is pretty bread-and-butter web-app stuff though: work that needs to be done but no surprises, on well trodden paths. This feels like it could be something that a UX person could add value to by making the process as pleasant as possible so that users actually fill it out without much resentment. 

### CityReq2 (Data is summarized by census tract)
#### CityReq2.1
>For each census tract, data is aggregated to represent the broadband experience in the area
- A minimum of 5 responses is required for any data to be reported in a census tract

#### CityReq2.2
>Broadband experience is defined as the number of wired providers observed to offer high speed residential service in the tract. 
- Dark green. Two or more gigabit providers observed (Download speed > 900mbps)
- Light green. One or more providers observed (Download speed >900mbps)
- Light yellow. Two or more providers observed providing broadband (Download speed >20mpbs)
- Yellow. One or more providers observed providing broadband internet service (Download speed >20mbps)
- Light red. One or more providers observed providing internet service (Download speed >7mpbs)
- Red. No providers providing atleast 7mbps internet service.

### CityReq3 (User views the broadband map)
#### CityReq3.1
>Map shows an overlay of census tracts over the City, with each tract color-coded by the state of broadband experience in the tract as defined in the summary section.

#### CityReq3.2
>Users may click on a tract to see more detail for the area, including:
- Wireline providers available
- Average speed/latency by provider in the area
- Other insight into performance (e.g. performance by time of day)

#### CityReq3.3
>Map also provides a city-level summary of performance by provider
- Average speed/latency
- Performance by time of day
- Wired vs. wireless performance
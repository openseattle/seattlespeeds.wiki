M-Lab collects the data from [NDTP](#ndtp) tests run around the world and stores that in Google's cloud. Note that the M-Lab system is very consciously not collecting [PII](http://en.wikipedia.org/wiki/Personally_identifiable_information) on tests run, for various good reasons. Yet the context of this project is different and so it may very well collection PII, **with explicit opt-in from users.**

## Table of Contents
- [Chris Ritzo's docs highlights](#ritzo-highlights)
- [General M-Lab resources](#m-lab-resources-general)
- [Portal development](#portal-development)
- [M-Lab prototype](#prototype)
- [NDTP](#ndtp)
- [JFT notes](#jft-notes)

## Chris Ritzo's docs highlights<a name='ritzo-highlights'></a>
At the 2015-04-19 meeting, specific to the issue of getting data out of M-Lab Chris Ritzo pointed out and went over a few documents to John Tigue.

- [How to Run Basic Cloud SDK Queries on the M-Lab Dataset](https://docs.google.com/document/d/1Y97QwbSIHGN_Q6BaWD5z-Zh_I0uKe95S_9jkDh3fWYY/edit)
- [M-Lab Data Storage Access Overview](https://docs.google.com/document/d/1d0_XqtVAaMdbrijEnDgKZ-ZpHYCgZSpiRnS_VxozgXA/edit)
- [Telescope](https://github.com/m-lab-tools/telescope)
  - Telescope is Phython code which is acts as an API'd client for getting data out of M-Lab's store in Google BigQuery


## General M-Lab Resources<a name='m-lab-resources-general'></a>
[This is copied over from the etherpad from the 2015-04-19 meeting.]
- [M-Lab Public Discuss mailing list](https://groups.google.com/a/measurementlab.net/forum/?fromgroups#!forum/discuss)
- [M-Lab support email address](mailto:support@measurementlab.net)
- [M-Lab Data Storage Access Overview](http://goo.gl/VEzHoO)
- [How to Run Basic Cloud SDK Queries on the M-Lab Dataset](http://goo.gl/Ek851t)
- [NDT Fields and Descriptions](https://docs.google.com/a/opentechinstitute.org/spreadsheets/d/1l-WdnbYAlkXBSlkazXHYso7Lvo_8HlDNDJSLwd1ustg)
- [M-Lab Telescope](https://github.com/m-lab-tools/telescope)

## Portal Development<a name='portal-development'></a>
[This is derived from the etherpad from the 2015-04-19 meeting.]
- Portal examples 
  - Best e.g.: [Canadian Internet Registration Authority .CA Performance Test](http://performance.cira.ca/)
  - Additional portal example: [Greece](http://hyperiontest.gr)
  - Additional portal example: [Austria](https://www.netztest.at/en/Karte)
- [Prototype measurement test](http://files.opentechinstitute.org/~critzo/mlab/examples/ndt-javascript-client/examples/d3_circle/)
  - [Code for test prototype](https://github.com/m-lab/ndt-javascript-client)

## The prototype by M-Lab<a name='prototype'></a>
In advance of the 2015-04-19 meeting with folks from Code for Seattle, M-Lab put together a prototype HTML/JavaScript app which provides a map of Seattle with previous NTD tests aggregated into a hex tiling of the city.
- [M-Lab's Prototype map](http://files.opentechinstitute.org/~kinkade/bq2geojson/html/)
- [Code for map prototype](https://github.com/m-lab/bq2geojson)

## NDTP<a name='ndtp'></a>
- https://code.google.com/p/ndt/wiki/NDTProtocol
- An effort of Internet2
  - http://software.internet2.edu/ndt/
  - http://www.internet2.edu/products-services/performance-analytics/performance-tools/
- [NDT client and server, written in JavaScript](https://github.com/m-lab/ndt-javascript-client)

### M-Labs NDT Fields and Descriptions
- There is a spreadsheet, [NDT Fields and Descriptions](https://docs.google.com/spreadsheets/d/1l-WdnbYAlkXBSlkazXHYso7Lvo_8HlDNDJSLwd1ustg/edit#gid=0), which describes all the fields related to NDTP tests run against M-Labs globally situated servers.
- M-Lab collects route data, about 33 `paris_traceroute` prefixed fields
- Many `web100` prefixed fields

## JFT notes <a name='jft-notes'></a>
This is a collection of rather disorganized but seemingly relevant notes related to M-Labs, gathered by John F Tigue (JFT).

### Notes gathered at the 2015-04-19 meeting
- Dev may involve installing Google's Cloud SDK
  - http://bigquery.google.com 
- Canada has a "portal" (in M-Lab's terminology) cira.ca which saves M-Lab data (and more PII data) to postgreSQL
  - http://performance.cira.ca/

### Notes gathered later than the 2015-04-19 meeting
- M-Labs is using [Paris Traceroute](http://www.paris-traceroute.net/) which is described as follows:

>"Paris Traceroute is a new version of the well-known network diagnosis and measurement tool.
>  
>Why should you use Paris traceroute?
>Because traceroute fails in the presence of routers that employ load balancing on packet header fields.

In the M-Labs data store the information is stored in multiple fields (roughly 33 fields), which all start with the prefix `paris_traceroute_hop`.
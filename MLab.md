This page serves as a central clearing house for M-Lab (sorry, no dashes in page names in GitHub wikis) related information relevant to the SEANetMap project.
  
If you are a developer looking for information on how to get started, check out [[Developer guide]].

For a quick introduction to what M-Lab is all about check out the  
[Measurement Lab introductory video on YouTube](https://www.youtube.com/watch?v=RnIVMfBP4So) (less than 3 minutes).

## Table of Contents
- [Prototype by M-Lab](#prototype)
- [General M-Lab resources](#m-lab-resources-general)
- [Chris Ritzo's docs highlights](#ritzo-highlights)
- [Portal development](#portal-development)
- [Personally identifying information](#pii)
- [NDT and related protocol](#ndt-and-ndtp)

## The prototype by M-Lab<a name='prototype'></a>
In advance of the 2015-04-19 meeting with folks from Code for Seattle, M-Lab put together a prototype HTML/JavaScript app which provides a map of Seattle with previous NDT test results aggregated into a hex tiling of Seattle.
- [M-Lab's Prototype map](http://files.opentechinstitute.org/~kinkade/bq2geojson/html/)
- [Code for map prototype](https://github.com/m-lab/bq2geojson) (i.e. `bq2geojson`)

Notice how the prototype is entitled `M-Lab hexbinned maps using Turf.js` (in this case, Turf is used in Node, not the browser) and that the code's repo is called bq2geojson, where "bq" is short for Google's BigQuery which is where M-Lab stores the NDT test results data.

## General M-Lab Resources<a name='m-lab-resources-general'></a>
[Much of this was simply copied over from [the etherpad from the 2015-04-19 meeting](https://etherpad.net/p/Build_a_Broadband_map_for_Seattle), which may well have even more info in it than is curated here.]

- http://measurementlab.net
- https://github.com/m-lab-tools
- [M-Lab Public Discuss mailing list](https://groups.google.com/a/measurementlab.net/forum/?fromgroups#!forum/discuss)
- [M-Lab support email address](mailto:support@measurementlab.net)
- [M-Lab Data Storage Access Overview](http://goo.gl/VEzHoO)
- [How to Run Basic Cloud SDK Queries on the M-Lab Dataset](http://goo.gl/Ek851t)
- [NDT Fields and Descriptions](https://docs.google.com/a/opentechinstitute.org/spreadsheets/d/1l-WdnbYAlkXBSlkazXHYso7Lvo_8HlDNDJSLwd1ustg)
- [M-Lab Telescope](https://github.com/m-lab-tools/telescope)

## Chris Ritzo's docs highlights<a name='ritzo-highlights'></a>
(These 3 documents are in the list above; these are the one which are probably best to start learning with.)

Chris Ritzo was one of the two M-Lab folks present at the 2015-04-19 meeting. Specific to the issue of getting data out of M-Lab, he pointed out a few document worth knowing about. Those are the following:
- [How to Run Basic Cloud SDK Queries on the M-Lab Dataset](https://docs.google.com/document/d/1Y97QwbSIHGN_Q6BaWD5z-Zh_I0uKe95S_9jkDh3fWYY/edit)
- [M-Lab Data Storage Access Overview](https://docs.google.com/document/d/1d0_XqtVAaMdbrijEnDgKZ-ZpHYCgZSpiRnS_VxozgXA/edit)
- [Telescope](https://github.com/m-lab-tools/telescope)
  - Telescope is Python code which is acts as an API'd client for extract raw measurements data out of M-Lab's store in Google BigQuery

## Portal Development<a name='portal-development'></a>
In M-Lab's terminology, SEANetMap is a "portal."
 
The follow are examples of portals that use M-Lab's services:
- Best: [Canadian Internet Registration Authority .CA Performance Test](http://performance.cira.ca/)
  - Canadian has a portal, cira.ca which saves M-Lab data (and more PII data than M-Lab wishes to store) to PostgreSQL
  - Notice how it asks to [use the browsers geolocation info](https://github.com/codeforseattle/seanetmap/issues/5).

- [Greece](http://hyperiontest.gr)
- [Austria](https://www.netztest.at/en/Karte)

## Personally identifying information<a name='pii'></a>
M-Lab collects the data from NDTP runs from around the world and stores that datat in Google's cloud. Note that the M-Lab system is very consciously not collecting [PII](http://en.wikipedia.org/wiki/Personally_identifiable_information) on tests run, for various good reasons. Yet the context of this project is different and so it may very well collection PII, **with explicit opt-in from users.** Any info above and beyond what M-Lab collects will need to be kept at SEANetMap servers. This has not been defined yet.

## NDT and NDTP<a name='ndt-and-ndtp'></a>
The Network Diagnostic Tool (NDT) is client and server software which communicates via the Network Diagnostic Tool Protocol (NDTP). SEANetMap uses [ndt-javascript-client](https://github.com/m-lab/ndt-javascript-client), a JavaScript NDT client implementation which communicates via WebSockets.

An example app demoing ndt-javascript-client performing an NDT run with the progress and results rendered via D3 is at: [Prototype measurement test](http://files.opentechinstitute.org/~critzo/mlab/examples/ndt-javascript-client/examples/d3_circle/)

[NDT's home page](https://code.google.com/p/ndt/) describes the tool as:
>The Network Diagnostic Tool (NDT) is a client/server program that provides network configuration and performance testing to a users desktop or laptop computer. The system is composed of a client program (command line or java applet) and a pair of server programs (a webserver and a testing/analysis engine). Both command line and web-based clients communicate with a Web100-enhanced server to perform these diagnostic functions. Multi-level results allow novice and expert users to view and understand the test results.

[The protocol's home site](https://code.google.com/p/ndt/wiki/NDTProtocol) describes NDTP as follows:
>The Network Diagnostic Tool (NDT) is a client/server program that provides network configuration and performance testing to a user's computer. It uses a well-defined protocol (Network Diagnostic Tool Protocol - NDTP) to provide a reliable communication link between client and server. This protocol documentation is sufficient to allow outside parties to write compatible NDT clients without consulting the NDT source code. This documentation contains a state transition diagrams detailing the various states that the components (both server and client) can be in, and the valid messages that can or will be transmitted or received in those states.

NDTP is an effort of Internet2
- http://software.internet2.edu/ndt/
- http://www.internet2.edu/products-services/performance-analytics/performance-tools/

### M-Lab NDT Fields and Descriptions
- The main M-Lab's NDTP test results are stored in Google BigQuery.
- There is a spreadsheet, [NDT Fields and Descriptions](https://docs.google.com/spreadsheets/d/1l-WdnbYAlkXBSlkazXHYso7Lvo_8HlDNDJSLwd1ustg/edit#gid=0), which describes all the fields related to NDTP tests run against M-Lab's globally situated servers.
- Many `web100` prefixed fields
- Many (about 33) `paris_traceroute` prefixed fields
 
M-Lab collects route data from [Paris Traceroute](http://www.paris-traceroute.net/) which is described as follows:
>"Paris Traceroute is a new version of the well-known network diagnosis and measurement tool.
>  
>Why should you use Paris traceroute?
>Because traceroute fails in the presence of routers that employ load balancing on packet header fields.
In M-Lab's data store the information is stored in multiple fields (roughly 33 fields), which all start with the prefix `paris_traceroute_hop`.
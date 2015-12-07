![Southpark Cable Co. President](http://www.cabletv.com/wp-content/uploads/23880/southpark2-e1381512103454.png)

This is the start page of the wiki for the **SEANetMap** project, a collaboration between [[M-Lab|MLab]] and [Open Seattle](http://openseattle.org/). SEANetMap is web-based technology for communal situational awareness of the local broadband environment.
Individuals run network performance tests, the City of Seattle collects the crowd-sourced network test data, and provides reports on the quality of broadband service throughout the city, while protecting individuals privacy.

## Demo
The latest release of the code, as deployed by the City of Seattle, is live at [http://broadbandmap.seattle.gov/](http://broadbandmap.seattle.gov/)

(Note that the domain name broadbandtogether.com has no official connotations associated with it. It is simply a domain at which to demo the code.)

## Calendar<a name='calendar'></a>
### 2015-05-26: Status meeting
- TBD

### 2015-05-28: Code for Seattle's Civic Hack Night
- Civic Hacking Night at The Ninkasi Better Living Room 
- Thursday, May 28, 2015 6:00 PM to 9:00 PM
- http://www.meetup.com/Code-for-Seattle/events/222697558/

## Communication channels<a name='comms'></a>
The main communication channels at this time are:
- [This repo's issue tracker](https://github.com/codeforseattle/seanetmap/issues)
- The **fully public** email list with searchable archive: [seanetmap@googlegroups.com](mailto:seanetmap@googlegroups.com)
  - To read the archive
    - https://groups.google.com/d/forum/seanetmap
  - To subscribe
    - send email to [seanetmap+subscribe@googlegroups.com](mailto:seanetmap+subscribe@googlegroups.com)
    - or use [the web interface](https://groups.google.com/forum/#!forum/seanetmap/join)
  - To unsubscribe
    - https://groups.google.com/forum/#!forum/seanetmap/unsubscribe
- the #codeforseattle IRC channel on freenode.net (low traffic)

## Scope <a name='scope'></a>
The main goal at this time is to bang out a Seattle specific site. Yet it is very clearly a longer term goal to have a codebase which can easily be deployed by other localities. This Seattle site will be useful for Seattle, but might best be viewed as the version 1.0 "one for the pan" as we warm up and learn what reusable code will look like and what feature it will have.

## Status<a name='status'></a>
[Last updated 2015-05-24 by **[@JohnTigue](http://github.com/JohnTigue)**]

The code is live at http://broadband together

Infrastructure
- get CI/CD going for automatic deploys of the code

Code
- M-Lab's Leaflet-base, animatable report is working
- Angular is be adopted for the next round of front-end
- Backend database is getting built out
- MapMaper needs to be automated
- [Brett Miller's work](https://github.com/brett-miller/seattle-internet-analysis) needs to be integrated

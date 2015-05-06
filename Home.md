This is the start page of the wiki for the **SEANetMap** project, a collaboration between [[M-Lab|MLab]] and [Code for Seattle](http://codeforseattle.org/), which aims to crowd source network performance statistics for Seattle's broadband.

The main communication channels at this time are:
- [This repo's issue tracker](https://github.com/codeforseattle/seanetmap/issues)
- the #codeforseattle IRC channel on freenode.net (low traffic)

## Table of Contents
- [Introduction](#introduction)
- [Scope](#scope)
- [Status and road map](#status)
- [Calendar](#calendar)
  - [2015-05-07](#2015-05-07): Code for Seattle's Civic Hack Night
  - [2015-05-12](#2015-05-12): Seattle Citizens Technology Advisory Board
  - [2014-05-13](#2015-05-13): CUGOS Spring Fling
  - [2015-05-14](#2015-05-14): Code for Seattle's Civic Hack Night
  - [2015-05-21](#2015-05-21): Code for Seattle's Civic Hack Night
- [Archive of meeting](#history)
  - [Pre 2015-04-19 Work by M-Lab](#prototype-work-by-mlab)
  - [2015-04-19 meeting](#2015-04-19-meeting)
  - [2015-04-23 meeting](#2015-04-23-meeting)
  - [2015-04-30 meeting](#2015-04-19-meeting)

## Introduction<a name='introduction'></a>
Quoting the original meetup intro:
> Code for Seattle is teaming up with M-Lab to work on a city broadband map for Seattle! The goal is to build an online tool for collecting and visualizing speed test data, and allowing citizens to easily compare internet options and costs.  
  
Check out the following less than 3 minute video for a quick idea of what M-Lab is all about:  
https://www.youtube.com/watch?v=RnIVMfBP4So

## Scope <a name='scope'></a>
The main goal at this time is to bang out a Seattle specific site. Yet it is very clearly a longer term goal to have a codebase which can easily be deployed by other localities. This Seattle site will be useful for Seattle, but might best be viewed as the version 1.0 "one for the pan" as we warm up and learn what reusable code will look like and what feature it will have.

## Status and road map<a name='status'></a>
[Last updated 2015-05-06 by JFT]

Most work at this time is organizational in nature: build out documentation in the wiki (requirements, architecture overview, developer guide, deploy guide, testing processes), lay down code's structure and test framework, get CI/CD going, etc. Very little actual coding is happening.

Currently, we are still integrating the two codebases given to us by M-Lab:
- [Leaflet map w/ hexbin'd plot of aggregated test speed. Hex color = speed](http://files.opentechinstitute.org/~kinkade/bq2geojson/html/)
- [NDT JavaScript w/ D3 circle as progress bar](http://files.opentechinstitute.org/~critzo/mlab/examples/ndt-javascript-client/examples/d3_circle/)
- [Brett Miller's work](https://github.com/brett-miller/seattle-internet-analysis) has yet to be integrated.

The only other concretely define feature at this time is:
- [John Tigue](https://github.com/JohnTigue) is working on a Leaflet map with test speeds aggregated by Seattle City Council districts (see [#1](https://github.com/codeforseattle/seanetmap/issues/1)).

The current milestone is simply the above tasks with a fully fleshed out dev and deploy process. That would be significant: a new project off the ground on its own terms.

After that there would still be a LOT of work to do, which has not been well defined. Really what was just describe is just step one: get the project unified and automatic.

So no schedule, and no roadmap past the next corner. Yes, clearly we know where we want to go roughly but not with discrete actionable tasks that can be taken up in a loosely couple group.

## Calendar<a name='calendar'></a>
### 2015-05-07<a name='2015-05-07'></a>
- Thursday May 7, Civic Hacking Night at Socrata, 6p.m to 9:00p.m  
- http://www.meetup.com/Code-for-Seattle/events/222133718/

### 2015-05-12<a name='2015-05-12'></a>
- Tuesday May 12, Seattle Citizens Technology Advisory Board
- http://www.meetup.com/Code-for-Seattle/events/222327790/

###2015-05-13<a name='2015-05-13'></a>
- Wednesday May 13, CUGOS Spring Fling, all day
- University of Washington in Seattle 
- http://cugos.org/2015-spring-fling/

### 2015-05-14<a name='2015-05-14'></a>
- Civic Hacking Night at Impact Hub Seattle
- Thursday, May 14, 2015 6:00 PM to 9:00 PM
- http://www.meetup.com/Code-for-Seattle/events/222327819/

### 2015-05-21<a name='2015-05-21'></a>
- Civic Hacking Night at Impact Hub Seattle
- Thursday, May 21, 2015 6:00 PM to 9:00 PM
- http://www.meetup.com/Code-for-Seattle/events/222327833/

## Archive of meetings<a name='history'></a>
### Pre 2015-04-19 Work by M-Lab<a name='prototype-work-by-mlab'></a>
Quoting the meetup.com announcement:
> M-Lab staff have put together a prototype map of data aggregation to help seed the work at the hackathon. That prototype is viewable here:  
http://files.opentechinstitute.org/~kinkade/bq2geojson/html/  

>And the code is here:  
https://github.com/m-lab/bq2geojson and https://github.com/m-lab/ndt-javascript-client

[JFT: I believe the M-Lab folks banged this prototype out during the two weeks before the 2015-04-19 meetup.]

### 2015-04-19 SEANetMap meeting #1 <a name='2015-04-19-meeting'></a>
- Meeting was at SPL Montlake
The first meeting for this project happened at the Seattle Public Library in Freemont: [Build a Broadband map for Seattle](http://www.meetup.com/Code-for-Seattle/events/221717771/).

The main minutes of the meeting can be found at:  
https://etherpad.net/p/Build_a_Broadband_map_for_Seattle

### 2015-04-23, SEANetMap meeting #2 <a name='2015-04-23-meeting'></a>
- http://www.meetup.com/Code-for-Seattle/events/221913855/
- Meeting was in Ballard.
- This wiki started.
- Server local storage work started.

### 2015-04-30<a name='2015-04-19-meeting'></a>
April 30, Civic Hacking Night at Impact Hub Seattle, 6p.m to 9:00p.m  
RSVP: http://www.meetup.com/Code-for-Seattle/events/221400416/  

It is not clear if anything SEANetMap related happened at that meeting. JFT was not present so cannot comment.

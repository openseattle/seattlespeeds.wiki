This is the start page of the wiki for the **SEANetMap** project. 

[JFT: I just made up that cap/lower-case choiceset now. I am completely unattached to it, and as is it looks awkward.]

## Table of Contents
- [Introduction](#introduction)
- [Scope](#scope)
- [Status, schedule, and road map](#status)
  - [2015-04-19-meeting](#2015-04-19-meeting)
- [Further information](#further-information)

## Introduction<a name='introduction'></a>
Quoting the original meetup intro:
> Code for Seattle is teaming up with M-Lab to work on a city broadband map for Seattle! The goal is to build an online tool for collecting and visualizing speed test data, and allowing citizens to easily compare internet options and costs.  
  
> M-Lab staff have put together a prototype map of data aggregation to help seed the work at the hackathon. That prototype is viewable here:  
http://files.opentechinstitute.org/~kinkade/bq2geojson/html/  
  
>And the code is here:  
https://github.com/m-lab/bq2geojson and https://github.com/m-lab/ndt-javascript-client

## Scope <a name='scope'></a>
[TBD]

## Status, schedule, and road map<a name='status'></a>
This is rather undefined as of 2015-04-23
- [John Tigue](https://github.com/JohnTigue) is working on a map report which show the net test grouped by Seattle City Council District (see [#1](https://github.com/codeforseattle/seanetmap/issues/1)).

### 2015-04-19 meeting at SPL Montlake<a name='2015-04-19-meeting'></a>
The first meeting for this project happened at the Seattle Public Library in Freemont: [Build a Broadband map for Seattle](http://www.meetup.com/Code-for-Seattle/events/221717771/).

The main minutes of the meeting can be found at:  
https://etherpad.net/p/Build_a_Broadband_map_for_Seattle

## Further information<a name='further-information'></a>
[JFT: this info belongs on a separate page]

Specific to the issue of getting data out of M-Lab Chris Ritzo pointed out and went over a few documents.

- [How to Run Basic Cloud SDK Queries on the M-Lab Dataset](https://docs.google.com/document/d/1Y97QwbSIHGN_Q6BaWD5z-Zh_I0uKe95S_9jkDh3fWYY/edit)
- [M-Lab Data Storage Access Overview](https://docs.google.com/document/d/1d0_XqtVAaMdbrijEnDgKZ-ZpHYCgZSpiRnS_VxozgXA/edit)
- [Telescope](https://github.com/m-lab-tools/telescope)
  - Telescope is Phython code which is acts as an API'd client for getting data out of M-Lab's store in Google BigQuery

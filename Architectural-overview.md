<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. SEANetMap: Architecture</a>
<ul>
<li><a href="#sec-1-2">1.2. Introduction</a></li>
<li><a href="#sec-1-3">1.3. Caution regarding development risks</a>
</li>
<li><a href="#sec-1-4">1.4. Limitations</a></li>
<li><a href="#sec-1-5">1.5. Project by component</a>
<ul>
<li><a href="#sec-1-5-1">1.5.1. Front end</a></li>
<li><a href="#sec-1-5-2">1.5.2. Back end</a></li>
</ul>
</li>
<li><a href="#sec-1-6">1.6. City of Seattle's deploy specific issues</a></li>

</ul>
</li>
</ul>
</div>
</div>


# SEANetMap: Architecture<a id="sec-1" name="sec-1"></a>


## Introduction<a id="sec-1-2" name="sec-1-2"></a>

SEANetMap is a join project between M-Lab and Code for Seattle with
the goal of developing a liberally licensed, open source codebase for
citizens to run broadband network performance tests and compare their
results with what other people are experiencing across the area and
network providers. The aggregate results dataset is to be publicly
available as a social good for further analysis, yet provided in a
fashion that respects concerns regarding [personally identifiable information](http://en.wikipedia.org/wiki/Personally_identifiable_information).

Initially, the project will be specific
to Seattle, yet it is a goal to make the codebase reusable for deployment in other localities.

This document is an architectural overview of the project.

## Caution regarding development risks<a id="sec-1-3" name="sec-1-3"></a>

Even though SEANetMap is a not-for-profit open source project rather than a
commercial product, it is intended to be quickly consumed by
non-technical end users at a decent volume of traffic.  As such it may
well be wise to not go further out on any more technology limbs than is required.

Consider a 2015-03-30 article, entitled [Choose Boring
Technology](http://mcfunley.com/choose-boring-technology), which councils caution regarding the
explore-versus-exploit trade-offs implicit in architectural choices.
Basically, the article provides a list of self-check questions for any
architect.

> "Let's say every company gets about three innovation tokens. You can
> spend these however you want, but the supply is fixed for a long
> while."

This mindset has guided the choices as described in this document, at least for the first major release which is all this document is concerned with.


## Limitations<a id="sec-1-4" name="sec-1-4"></a>
Limitations of the technical solution are enumerated in this section

-   Internet Explorer 8 and below are not supported due to SEANetMap's dependency on AngularJS 1.3.
-   There are currently some AWS dependencies on the sever side as deployed (e.g. Amazon Lambda is use) yet those could easily be rewire to another infrastructure provider context.

## Project by component<a id="sec-1-5" name="sec-1-5"></a>

M-Lab has certainly provided all the basis code needed for a modern
looking web site to act as a client of M-Lab's NDT test service and
aggregated test results data.  In M-Lab's terminology, the codebase
that Code for Seattle is working on is called a "portal."

The main goal at this time is to build out a Seattle specific portal.
Yet it is very clearly a longer term goal to have a codebase which can
easily be deployed by other localities. The Seattle specific site will
be useful for Seattle, but might best be viewed as the "[pilot system](http://en.wikipedia.org/wiki/The_Mythical_Man-Month#The_pilot_system)"
version 1.0 as we warm up and learn what reusable code will look like
and what feature it will have. For example, how will it be white
labeled, re-skinned, localized, etc.

Currently, the two codebases provided by M-Lab are still being
integrating into the SEANetMap codebase. Those two codebases being:

-   [a Leaflet map](http://files.opentechinstitute.org/~kinkade/bq2geojson/html/) with hexbinned plot of aggregated test speed, where hex color = speed
-   [a NDT JavaScript test runner](http://files.opentechinstitute.org/~critzo/mlab/examples/ndt-javascript-client/examples/d3_circle/) with a D3 circle as clock-faced progress bar

The only other concretely define novel feature at this time is:

-   a Leaflet map report with test speeds aggregated by Seattle City Council districts

Simply the above two goals with a fully fleshed out dev and deploy
process is the current milestone being aimed for. Achieving that would be significant: a new
project off the ground, on its own terms, with deployed client and server code. 
Yet from a longer term perspective that really is only Step One. Although
clearly we know where we want to go roughly, many details need to be fleshed out.

For simple organization, the following sub-sections are ordered from the front end (HTML and JavaScript running in a users web browser)
to the back end, which for this project ends where the SEANetMap server acts as a client to M-Lab's servers.


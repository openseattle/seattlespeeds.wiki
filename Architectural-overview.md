<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. SEANetMap: Architecture</a>
<ul>
<li><a href="#sec-1-1">1.1. Document status</a>
<ul>
<li><a href="#sec-1-1-1">1.1.1. Version history</a></li>
</ul>
</li>
<li><a href="#sec-1-2">1.2. Introduction</a></li>
<li><a href="#sec-1-3">1.3. Caution regarding development risks</a>
<ul>
<li><a href="#sec-1-3-1">1.3.1. JavaScript justification</a></li>
</ul>
</li>
<li><a href="#sec-1-4">1.4. Limitations</a></li>
<li><a href="#sec-1-5">1.5. Project by component</a>
<ul>
<li><a href="#sec-1-5-1">1.5.1. Front end</a></li>
<li><a href="#sec-1-5-2">1.5.2. Back end</a></li>
</ul>
</li>
<li><a href="#sec-1-6">1.6. City of Seattle's deploy specific issues</a></li>
<li><a href="#sec-1-7">1.7. Out of scope for v1.x</a>
<ul>
<li><a href="#sec-1-7-1">1.7.1. Heat maps</a></li>
<li><a href="#sec-1-7-2">1.7.2. Containerization</a></li>
<li><a href="#sec-1-7-3">1.7.3. User registration</a></li>
<li><a href="#sec-1-7-4">1.7.4. Hosting of map data</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>


# SEANetMap: Architecture<a id="sec-1" name="sec-1"></a>

## Document status<a id="sec-1-1" name="sec-1-1"></a>

This is Draft 2015-05-16-01 of John Tigue's architectural overview of [the SEANetMap project](https://github.com/codeforseattle/seanetmap).

The other documents in this set can be found in [the index](index.md).

On Thursday, 2015-05-16 this document was migrated into the project's wiki.

<https://github.com/codeforseattle/seanetmap/wiki/Architectural-overview>

Feedback can be given (and is most welcome, email such to john@tigue.com).

### Version history<a id="sec-1-1-1" name="sec-1-1-1"></a>

The version are named with the pattern DATE-SERIAL, where DATE is of
the from YYYY-MM-DD and SERIAL is a two digit code, reset to 0l each
day. For example, 2015-05-04-01 is the first release of May 4th, 2015.

-   2015-05-05-01
    -   First public release
    -   A very rough draft, published simply to announce that work was proceeding on it.
-   2015-05-04-01
    -   Linked via email
    -   First version worth even reading. Represents a brain-dump by John Tigue after wrapping his head around the complete project scope, and not scope.
-   2015-05-05-01
    -   cleaned up text
    -   added more broadband provider names
    -   fixed links
-   2015-05-07-01
    -   First diagrams
    -   A very rough draft, published simply to announce that work was proceeding on it.
-   2015-05-16-01
    -   Dropping latest as plans seem to be changing and so leave this as a record before that.
-   2015-05-18-01
    -   More flesh on various bones. bq2geojson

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

### JavaScript justification<a id="sec-1-3-1" name="sec-1-3-1"></a>

This section can be skipped by any reader already on-board with using NodeJS as the base for the server.
JavaScript in the client browsers is not a controversial choice for this project, 
as without such the maps (Leaflet base) would not work and the network tests could not be performed.

In a certain easiest-way-forward sense, the decision to use JavaScript
as the primary coding language was made before Code for Seattle got
involved with this project at the meeting of 2015-04-19.  The initial
code as given to Code for Seattle is written in JavaScript, where
"initial code" means [the code for the prototype site](https://github.com/m-lab/bq2geojson) put together by
M-Lab (client-side JavaScript leveraging Leaflet maps, and NodeJS
based JavaScript extracting data from M-Lab's data repository and
generating GeoJSON maps) as well as the Network Diagnostic Tool (NDT) [JavaScript client code](https://github.com/m-lab/ndt-javascript-client) which
works in browsers and NodeJS. 

Once JavaScript is a given (as is the case with this project), then NodeJS for the server is a natural choice. 
NodeJS is simply a JavaScript engine running as net server and has arguable "crossed the chasm" and been adopted by the mainstream web developer community.

Further, the market is rapidly responding to the need for a full
ecosystem around NodeJS.  In terms of business "social proof" evidence
of NodeJS being full-scale ready for prime time web infrastructure
consider recent developments out of two of the biggest cloud
providers.

-   Microsoft 
    -   Microsoft's [NTVS](http://www.infoworld.com/article/2902172/node-js/microsoft-brings-node-js-debugging-to-visual-studio.html) (Node.js Tools 1.0 for Visual Studio) brings NodeJS
        front-and-center into the MS shops. For them Microsoft's Visual Studio can now be used for dev, debug, and
        deploy-to-Azure of NodeJS. (NodeJS: the Google JavaScript engine! It would seem that post-Balmer
        MSFT has come to terms with its current reality.)

-   Amazon
    -   With Lambda, Amazon has essentially recently made NodeJS the
        event-based scripting engine for all AWS services. AWS will
        quickly spin up a NodeJS environment and on initialization pass it the AWS
        service event that just occurred, say, new file uploaded to
        S3. Then custom bits of JavaScript perform appropriate event
        handling business, after which the machine is torn down. These
        microservices have to be short lived (they must end within 60
        seconds) yet they are cheap because no continually rented
        instance.
    -   [AWS Lambda – Run Code in the Cloud | AWS Official Blog](https://aws.amazon.com/blogs/aws/run-code-cloud/)
    -   [Why AWS Lambda is a Masterstroke from Amazon | Gigaom Research](http://research.gigaom.com/2015/01/why-aws-lambda-is-a-masterstroke-from-amazon/)

Here is a screen shot of Amazon's AWS console, the home page for admins and owners inside AWS:

![img](aws-console.png)

Notice how Lambda is the second item, right after EC2 which is the core product of AWS. Lambda is that important, and currently a distinguishing feature of AWS over competitors.

So, a single language for both the client and server web-apps makes
deeper sense than simply as a specious argument of one language to rule them all. For example, Google
DevTools in Chrome is arguably the most impressive debug and performance dev tool
to have come out of the last ten years of Open Source Software.
NodeJS is based on Google's V8 JavaScript engine so for NodeJS, DevTools is the
debugger and perf-tuner for the front-tier of the web-site (which in this case is the
site Code for Seattle is working on. M-Lab servers can be seen as
deeper in the service and are a complete separate issue).

Point is, there is a lot of not-immediately-obvious evidence which surprisingly adds up to "OK, sure
NodeJS" (or, more generally, the all-in-with-JavaScript architectural choice).
Of course, there is still tons of non-JavaScript technology needed
deeper in the system, but that is not the core issue of this project
as M-Lab already has that part going, and further as demonstrated by
Amazon's Lambda NodeJS will be penetrating deeper into such system as a solid choice for implementing microservices.

## Limitations<a id="sec-1-4" name="sec-1-4"></a>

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

### Front end<a id="sec-1-5-1" name="sec-1-5-1"></a>

"Front end" encompasses any HTML, CSS, and JavaScript sent over HTTP to a users browser.

![img](over-the-net.jpg)

The basic sequence overview from a network traffic view point is:

1.  The site is somehow arrived at, which will at least be a link from <http://seattle.gov>.
2.  The main UI (HTML, JavaScript, images, CSS, etc) is loaded into the browser
3.  During initialization, map tiles are loaded from MapBox
4.  Optionally, during the session the user may preform a network performance test against M-Lab servers.

1.  Provider identification

    There needs to be a dialog wherein users can identify their broadband provider.
    
    For Seattle the listed options should include ([amongst others?](https://github.com/codeforseattle/seanetmap/issues/6)):
    
    -   CenturyLink
    -   Clear
    -   Comcast
    -   CondoInternet
    -   Dish
    -   Frontier
    -   Verizon
    -   Wave
    -   and Resellers?
    
    See 1.5.2.4 for how the backend automatically identifies a users broadband provider.
    Even in the case that the broadband provider can be automatic identified, there are still cases where the user would want to override that.
    So there will always be a way for the user to specify their provider, and it will by default be set to what the server automatically determines via the MaxMind database.
    
    Clearly the list of providers should not be hardwired into HTML. Whether it comes out of a config file or a database it yet to be determined.

2.  Run and store network tests

    M-Lab servers are running the tests in terms of performing as NDTP servers, and they store the results of the test.
    SEANetMap triggers the test and its web pages host the UI for the test.
    This provides SEANetMap a hook into the workflow so that it can persist its own information about test run.
    For example, if a user is logged in and wants to see their previous test from other sessions, then SEANetMap needs to maintain that list
    of tests. Therefore, it needs to persist to storage the identities of tests run so that the specific past test results can be queried of M-Labs.
    
    The initial 1.0.x UI for the test will be based heavily on [the example provided by M-Labs](http://files.opentechinstitute.org/~critzo/mlab/examples/ndt-javascript-client/examples/d3_circle/).
    
    -   Currently only collecting testers IP
        -   [issue #5](https://github.com/codeforseattle/seanetmap/issues/5), could be gathering geo-location using HTML5 APIs

3.  Various data visualizations

    The test report visualizations will be the main value of this project.
    There are many possibilities, some are listed here.
    For 1.0.x only the basics are being aimed for.
    In particular any reports which require charts may be punted on.
    This may seem harsh but simple map reports are happening first as M-Lab provided code for such. 
    Charts will happen second.
    They will be implemented in [D3](http://d3js.org/) and D3-based charting libraries such as [C3.js](http://c3js.org/).
    
    -   Map centric
        -   [Test results aggregated by Seattle City Council District](https://github.com/codeforseattle/seanetmap/issues/1)
        -   Test results aggregated by regular hex tiling of the city
            -   Heat maps rather than hexes (definitely not in scope for 1.0.x)
    -   Provider centric
        -   Test results aggregated by broadband carrier
        -   Test results aggregated by price of service
    -   User centric
        -   a time series plot (maybe time of day/week as well) of a registered user's history of test results (upload, download, and latency). 
            This seems relatively basic, but not it is not basis so it is not clear if this will make it into version 1.0.x
        -   a time series plot for some geographical sub region ("What are my neighbor experiencing?") This is not basic an will probably not be part of 1.0.x
    
    Note:
    
    -   [YonasBerhe](https://github.com/codeforseattle/seanetmap/issues/2) started working on a viz implemented via angular-leaflet-directive (AngularJS hosting Leaflet)
        -   But "This portion of the project has been taken up by brett. (Data Visualization)"
        -   Not sure where that effort is at

4.  Net mapping tool similar to mtr

    As per [the home page of mtr](http://www.bitwizard.nl/mtr/) 
    
    > "combines the functionality of the 'traceroute' and 'ping' programs in a single network diagnostic tool."
    
    One look at a [screen shot](http://www.bitwizard.nl/mtr/screenshots.html) and it is easy to image the same UI implemented (better) in DOM/JavaScript, hopefully even a highly interactive D3-based visualization.
    
    It looks like Brett Miller has put a lot of nice work into just such a net mapping tool. The repo is at 
    <https://github.com/brett-miller/seattle-internet-analysis>
    
    This will hopefully be part of the site but the code is not in the main codeforseattle/seanetmap repo yet.
    
    This code base is Python but there is really no Web server besides [use of the venerable SimpleHTTPServer](https://github.com/brett-miller/seattle-internet-analysis/blob/master/site/server.py) for dishing up static files.
    So, any static files needed by his code will be served up by nginx.
    
    Somehow there will need to be scheduled process which kicks off this Python code to generate new route maps,
    but this will be very similar to how bq2geojson (NodeJS) is scheduled and drops into an external process to actually do the heavy lifting of talking to Google's BigQuery.
    
    1.  mtr-js
    
        Note that Miller's code is Python code. So this is not a direct
        re-implementation of mtr functionality in the browsers, rather it maps
        out the network from a server. There might still be a possibility of a
        mtr-js but that is out of scope now and we do not even know if the
        WebSocket API provides control of TTL which would be need to make it
        happen.

5.  Map layers

    There should be multiple layers to the map.
    
    -   [X] Hex tiling of city.
    -   [Political boundaries](https://github.com/codeforseattle/seanetmap/issues/1) which for the initial site (Seattle only) is the Seattle City Council District boundaries
        -   [ ] Seattle City Council Districts
        -   [ ] Census block
        -   [ ] Census tracks
    
    (Note, census tracts are larger than census blocks. Seemingly these boundaries are readily available in GIS software. Aggregating by block is finer info so probably preferable.)
    
    -   [ ] [Provider service areas](https://github.com/codeforseattle/seanetmap/issues/6) so that users can see where particular providers are operating. (There may be sub-sets, say, CenturyLink's fiber area, fiber to the home, etc.)
    
    For a user to configure the map view they are interested in (in terms of which layers to have rendered), there will need to be [a basic layer switcher control](https://www.mapbox.com/mapbox.js/example/v1.0.0/layers/).

6.  Dependencies

    Various existing codebases are used in the project. Here is a list of known current dependencies.
    
    -   Leaflet: for mapping. There is no competition.
    -   Mapbox: Also for mapping. It is currently in the code base. Have not figured out what it is being used for. Mapbox is heavily based on Leaflet. The Leaflet lead dev now works at Mapbox.
    -   Bookstrap: Pretty standard for base UI stuff these days. To keep things feeling fresh, the settings need to be tweaked to be **somehow** not the defaults.
    -   jQuery: will it ever go away. Why does it persist? It is in the code base.
    -   D3: Used in the NDT performance test UI. Later it will be used for various charting (say, C3 or custom).
    -   NDT (natch): this is the NDTP client which does the WebSocket work horse nitty gritty.
    -   AngularJS: ["Versions 1.3 and later of AngularJS dropped support for Internet Explorer 8."](http://en.wikipedia.org/wiki/AngularJS#Legacy_browser_support) Angular is arguably the most successful JS-client framework at this time.
        It started in 2009, when 1.0 in [mid 2010](https://github.com/angular/angular.js/blob/master/CHANGELOG.md#100-temporal-domination-2012-06-13), and the current 1.3.x branch is very stable.
        We might even adopt 1.4.x as it is due out in mid-2015.
        Angular 2.0 is only in alpha at this time and so it not being considered.
    
    Regarding the NDT code:
    
    -   [critzo](https://github.com/codeforseattle/seanetmap/issues/11): "Internet 2 will soon be releasing NDT v3.7.0
        (ndt-project/ndt#162), adding among other features Websockets
        support to enable a javascript native NDT client. Once this
        version is released, M-Lab will deploy it to our platform and
        update our client code to use our production servers rather
        than the test server it now points to
        (<https://github.com/m-lab/ndt-javascript-client>). After that's
        all done, the Seattle test code should be updated to include
        the most current production code."

### Back end<a id="sec-1-5-2" name="sec-1-5-2"></a>

![img](backend-1.jpg)

At its core SEANetMap is a NodeJS application.
In this diagram broadbandtogether.com is simply a dummy deploy site; SEANetMap will be deployed many places, including firstly by the City of Seattle.
In production deploy contexts NodeJS apps live behind reverse proxies, which in this diagram is nginx.
SEANetMap serves up the user experience via a web server front end.

Behind the scenes worker task (called services) are scheduled. The two primary ones at this time are:

1.  bq2geojson: 
    -   regularly builds maps by querying M-Lab for its historical test results stored in Google Big Query.
    -   Results should be caching of course and only new results queried for.
        -   at the heart of this process, Node starts a child process which calls Google bq CLI tool, passing it a NOSQL query file
    -   Results are cached locally as CSV files.
    -   Turf is used to aggregate the results into various bins to render maps of test results by:
        -   Seattle City District
        -   US Census track
        -   US Census block
        -   regular hex grid (to be a heat map eventually, hopefully)
2.  Brett Miller's route mapper
    -   This is python code

Both of the above hit M-Lab for data, one for routes and one for network performance results.

1.  Web server

    The web app is NodeJS-based.
    The main framework is Express.
    
    -   Static content should be hosted on a CDN.
        -   Currently any dependency with code in a CDN is to be leveraged. E.g. bootstrap, jQuery
    -   There should be a front (nginx) and a Node supervisor.
    -   There should be logging (via Bunyan to DTrace)

2.  bq2geojson

    -   [ ] The maps should be in a CDN for speed of delivery
    -   [X] The maps should be TopoJSON for smaller files
        -   By <span class="timestamp-wrapper"><span class="timestamp">[2015-05-17 Sun]</span></span>, bq2geojson is producing TopoJSON.
        -   [ ] some experimenting should be done to learn optimize those as is normally done (resolution vs speed of download, etc)
    -   bq2geojson should be configurable via the command lie such that the destination of the
        CSV files is modifiable, not hardwired. These internally computed directories are 
        then passed to the Enquirer within which to do its thing: park files.
    
    -   <http://files.opentechinstitute.org/~kinkade/bq2geojson/README.md>
    -   bq2geojson's README.md:
        This is small Node.js application which aims to
        make it relatively easy for just about anyone to fetch M-Lab
        data from Google BigQuery and convert it into a format
        (GeoJSON) that is easily usable by mapping software, Leaflet
        in this particular case.
    
    1.  Scheduling
    
        New maps need to be generated on a regular basis (schedule to be determined, monthly seems to be what M-Lab as been doing but hourly would be interesting).
        
        AWS Lambda can be scheduled on a clock.
        The scheduled task would start-up as scheduled, figure out what new maps need to be generated and
        Would tickle the regularly running Node server to begin the fetch.
        Alternatively, there may well be an EC2 instance dedicated to nothing but constantly generating maps, as it would be nice to constantly have very fresh maps.
    
    2.  Refactoring bq2geojson
    
        If bq2geojson could be refactored that would make it more useful in production.
        
        The refactoring would entail chunking the code into a module and 2 sub-modules: 
        
        -   The main index.js would essentially just be a command line options parser.
            -   Consider [using opimist, minimist, yargs, or commander or some other library](https://github.com/substack/node-optimist) to grunt the parsing task.
        -   The main module is what would normally be programmatically interacted with by index.js (i.e. var mlabProcessor = require('bq2geojson');) as well as by SEANetMap
        -   The Enquirer (sub-)module fetches CSV files (possibly cached locally which is already working in the code) and stores them locally
        -   The MapMaker (sub-)module would be told where to find the CSV files and then be tasked to turn them into aggregate report maps (GeoJSON or TopoJSON)
        
        For the default case, inside the Bq2Geojson module, it would require
        the Enquirer and the MapMaker but there should also be a way to do
        dependency injection on either or both.
        
        The Enquirer is that part which wakes up and is tasked to makes the first round of donuts &#x2013; the
        donuts in the first round being the CSV files from M-Lab central (BigQuery).
        There is already a caching mechanism to prevent repeated fetching of the same data.
        
        With this refactoring, other Enquirers could be uses by
        simply require()'ing a different module, say, one that
        gets the CSV files out of AWS stores, instead of being hardwired
        to BigQuery. (At this point, perhaps bq2geojson would need to be renamed.)
        
        The MapMaker is the core nugget. It having its own module would make things such that it 
        could be directly worked with if, say, the server already has the CSVs and just
        want to crank out some maps (no need for CLI parsing or Enquiring.)
    
    3.  Triggering bq2geojson
    
        For the AWS deploy, perhaps the CSVs from get stored in S3. In that
        case doing so could trigger Lambdas which would be the map maker (Note
        Lambdas need to run in < 60 seconds so it may well be that the CSVs
        need to be broken down into small chuncks.  This would allow for
        parallel processing. There would be a two stage process first rows of
        CSV are mapped to polygons, then the locally summarized by-polygon
        aggregated would be reduce to a single aggregate value per
        polygong. So this is map-reduce on Node via Lambda).
        
        And for folks who want to deploy in non AWS circumstances, there would
        be another doodad which simply combines the two together: run the
        enquirer and then have the map maker do its thing.  Point being that
        this variant is not dependent on AWS Lamba.
    
    4.  Generating maps (the MapMaker)
    
        The broadband performance maps are generated by \`bq2geojson\`. 
        \`bq2geojson\` is from M-Lab and there is nothing Seattle specific about it.
        Any real deploy of SEANetmap will hopefully have historical data from which to generate some maps, say one per month as was done in the bq2geojson demo.
        For the Seattle situation we have historical data.
        
        There are two context whereby these broadband performance maps are generated:
        
        1.  Pre-populating the map sequence with multiple historical data maps.
        2.  Updating the map sequence with new maps periodically.
        
        Both are done manually at this time. There should be an automatic process for both.
        
        For the deploy to AWS the maps will be generated on a schedule by [Lambda](http://aws.amazon.com/lambda/)
        
        > AWS Lambda functions can be triggered by external event timers, so functions can be run during regularly scheduled maintenance times or non-peak hours. For example, you can trigger an AWS Lambda function to perform nightly archive cleanups during non-busy hours.
        
        So, the workflow should look like:
        
        1.  new queries are run against BigQuery
        2.  the resulting CSVs are translated in Lambda to TopoJSON
        3.  the TopoJSON files are saved to S3
        4.  the files are put on the CloudFront CDN

3.  TopoJSON post-processing

    With any animation, the more "frames in the movie" the better. For SEANetMap's animated test results maps the more frames the better. Currently SEANetMap only does one frame per month and it is already hitting some performance issues. When we get to daily or even hourly frames we will be crushed.
    
    Currently each time-frame in the movie is a TopoJSON file. These come out of Turf which does the grunt work of aggregating NDT test results by political boundary. Turf is outputing TopoJSON, which is a nice improvement over GeoJSON of earlier but for this discussion the difference is just an detail.
    
    The next step in the evolution would be to post-process the time-frame maps in order to remove the feature geometries and only use the feature's political boundary ID (US Census block group ID, City Council District ID, etc). Currently the geometries (which are the heavy part of Geo/TopoJSON files) are repeat in each time-frame map. The idea is to only download the geometries once, since they do not change from time-frame to time-frame. There is a huge optimization available here in both network and CPU load.
    
    So, there would be only one map with the (heavy) geometries and associated IDs. That map would have no performance report data in it &#x2013; it would just be a plain TopoJSON file with each feature having a well-known ID. All the time-frame maps would have the performance report data for that time period, but no geometries &#x2013; features would only be referenced by an ID. At this point the time-frame maps are really just JSON data-structs. They could even be CSVs but GeoJSON/TopoJSON is good enough and make the correspondence to the real Geo/TopoJSON files explicit and we do not need to come up with a CSV "schema."
    
    The client would read the time-frame report maps (or, for argument's sake, the CSVs but really don't because the Leaflet community will balk) and then change the color of the features on the cloropleth map to correspond to the report data (notice how Geo/TopoJSON maps are not being constantly re-parsed and rendered via the DOM, which has to be a good thing in terms of CPU load).
    
    This has massive implications for how the map animation code works i.e. this is a costly issue to implement &#x2013; a total rebuild of the map animation machinery. I would not be surprised if someone has already worked this out in a reusable fashion. If not then this is an extremely cool feature that the Leaflet community will be quite happy to use. I.e. high status for any motivated dev.
    
    For reference sake, here's the GeoJSON spec for the terms used above.

4.  Lookup service provider based on client IP

    MaxMind's machinery can determine the provider ID by the client's IP. See <https://www.maxmind.com/en/geoip-demo>
    
    The NodeJS code for this is: <https://github.com/runk/node-maxmind>
    
    With node-maxmind determining the provider is literally a one-liner:
    
        // Internet Service Provider (ISP) lookup
        maxmind.init('/path/to/GeoISP.dat');
        var org = maxmind.getIsp('66.6.44.4');
    
    1.  Aside: DNS names provide clues
    
        In case anyone cares, DNS names can also provide hints as to the provider (SEANetMap does not do that).
        For example, although the following is not M-Lab related, consider this output from a [mtr](http://www.bitwizard.nl/mtr/):
        
            1. qwestmodem.domain.actdsltmp                                                                                       0.0%    20    3.4   3.8   1.8   9.5   2.5
            2. tukw                                                                                                              0.0%    20   24.4  28.8  22.8  75.4  13.2
            3. tukw                                                                                                              0.0%    20   23.7  24.9  22.2  40.2   3.9
            4. sea-edge-12.inet.qwest.net                                                                                        0.0%    19   26.9  25.4  23.1  29.6   1.6
            5. 63-158-222-114.dia.static.qwest.net                                                                               0.0%    19   23.6  24.4  22.7  28.7   1.4
            6. 66.249.94.212                                                                                                     0.0%    19   26.4  28.2  23.1  68.8  10.9
            7. 216.239.51.159                                                                                                    0.0%    19   23.3  24.2  22.7  27.7   1.3
            8. clients4.google.com                                                                                               0.0%    19   28.7  24.7  23.2  30.7   2.0
        
        Point being, from the "qwest" info from DNS, this is a CenturyLink customer. It would be very nice to pre-set a users ISP details based on such trivial look-up conclusions.

5.  SEANetMap data store

    1.  Status
    
        This is rather undefined at this time.
        A SQLite database is initialized but it is not known at this time what is being done with it, if anything.
        Main issue currently is [codeforseattle/seanetmap#4](https://github.com/codeforseattle/seanetmap/issues/4).
        
        -   [per-nilsson is on this front](https://github.com/codeforseattle/seanetmap/issues/4#issuecomment-95782804): "I'll take this on. Will store JSON in a text column in a sqlite database for now."
        -   Currently, there is a minimal database:  essentially just one table for storing JSON of test
        -   [seanetmap/setup-db.js](https://github.com/codeforseattle/seanetmap/blob/b4e1cf173427f428f6d0d87d39fb5e864c1e3a23/setup-db.js)
        
            dbConnection.run('CREATE TABLE test_results (json_data TEXT, ip_address TEXT, created_at TEXT)');
        
        -   As of <span class="timestamp-wrapper"><span class="timestamp">[2015-04-23]</span></span>, DB set up is documented in [the README](https://github.com/codeforseattle/seanetmap/commit/bede4f73689d165e239fc31fad0655fc0e42e814).
    
    2.  Possible directions
    
        -   Might be PostgreSQL eventually but sqlite at this time
            -   <http://postgis.net/>
        -   Mongo is used for this as well, although recent releases of PostgreSQL make it less important.
        -   We really don't know what data will be stored beyond what M-Lab
            keeps. They intentionally do not store PII, while that may not be a
            concern in this project, especially if we **very clearly** ask the
            citizens for permission to store PII.

6.  M-Lab interfacing

    There are two pieces of technology from M-Lab that are interesting for the
    purposes of SEANetMap acting as a client to M-Lab: bq2geojson and
    Telescope.  The former is Node code so it would seem to be a natural
    fit for SEANetMap, while the latter is Python code but is more mature code,
    lower level, and broader in scope. It would seem that both will be used.
    
    1.  bq2geojson
    
        -   code: <https://github.com/m-lab/bq2geojson>
        -   demo: <http://files.opentechinstitute.org/~kinkade/bq2geojson/html/>
        
        The demo is an animatable map of network performance test results.
        Each "frame of the movie" is a GeoJSON file generated by bq2geojson
        
        -   This is pretty much a solo work by Nathan Kinkade 
            -   <https://github.com/m-lab/bq2geojson/graphs/contributors>
        
        -   A Node command line tool for extracting data from M-Labs and plotting it in GeoJSON, one GeoJSON map per month.
        
        > "A tool to (relatively) easily convert M-Lab BigQuery data into hexbinned GeoJSON files and files necessary to make functional maps.
        > 
        > "This is small Node.js application which aims to make it relatively
        > easy for just about anyone to fetch M-Lab data from Google BigQuery
        > and convert it into a format (GeoJSON) that is easily usable by
        > mapping software, Leaflet in this particular case."
        
        So, good that it is Node based, and it is very specific about what it does:
        make GeoJSON from M-Lab queries. And it is already tested with
        Leaflet, which the project uses.
        
        -   From the README.md:
            -   "You will also need to have the Google Cloud SDK installed"
            -   Because for actual data fetching it:
                -   <https://github.com/m-lab/bq2geojson/blob/master/index.js#L274>
                -   var exec = require('child<sub>process'</sub>).execSync;
                -   var result = exec('bq query ' + bq<sub>opts</sub> + ' "' + query + '"', {'encoding' : 'utf8'});
            -   Then it uses [Turf](https://www.mapbox.com/developers/turf/) (server side, before run time i.e making static files for later servering via http server)
        
        -   There are 2 files (one for upload info and one for download info) which contain queries that will be made of BQ
            -   <https://github.com/m-lab/bq2geojson/tree/master/bigquery>
            -   these queries both have a single placeholder \`TABLENAME\` which the JavaScript will replace with a specific year<sub>month</sub> value before executing the query
                -   <https://github.com/m-lab/bq2geojson/blob/master/index.js#L175>
        
        -   High level:
            -   bq2geojson is invoked via the command line with a year and optional months as CLI params
            -   bq2geojson does some housekeeping (creating dirs, preparing NOSQL queries)
            -   a child<sub>process</sub> is kicked off use Google's bq CLI util for fetching a month's data as CSV.
                -   actually 2, one for upload info and one for download info
            -   Google returns a CSV file
            -   the file is converted from CSV to GeoJSON.
            -   Turf is used to hexbin the data.
            -   The result is a set of static files, GeoJSON, one for each month requested.
        
        -   The files sent from the server to the client, if they are actually GeoJSON
            then this seems like an excellent place to deploy TopoJSON. Hexes should be "compressable" about 6:1::GeoJSON:TopoJSON
            As is the files do seem to load rather slowly but that could be a number of issues.
    
    2.  Telescope
    
        <https://github.com/m-lab-tools/telescope>
        Telescope is a Python library by M-Lab for querying their Google BigQuery datastore.
        
        -   This could be a way SEANetMap gets data out of M-Lab and stored locally.
        
        There are tools for Node to work with Python code, so the bridge could be made:
        
        -   <https://www.npmjs.com/package/python-shell>
        -   <http://ianhinsdale.com/code/2013/12/08/communicating-between-nodejs-and-python/>

7.  M-Lab services

    The project's wiki already has [a page of M-Lab related information](https://github.com/codeforseattle/seanetmap/wiki/MLab), which will
    not be repeated in this document since this document itself is to eventually
    be a page in that wiki.
    
    SEANetMap is only a client of M-Lab's data. It does not tightly
    integrate with M-Lab servers and data store.  NDTP tests are run
    against M-Lab server (for setting up and managing the test and pumping
    test data through pipes). The bulk of the test result data is stored
    in M-Lab.
    
    SEANetMap stores additional information, linked to the tests, in its own datastore. 
    This includes PII which is intentionally not gather by M-Lab for reason relating to privacy concerns in the context of intrusive governments in certain parts of the world.
    
    1.  Notes on M-Lab DB schema
    
        -   <https://github.com/m-lab/bq2geojson/blob/master/index.js#L160>
            -   seems NDT results are stored in table by year<sub>month</sub>.
        -   M-Lab stores route information (Paris traceroute) gathered during the NDTP tests.
            -   This information includes identifying information of the various routers that the TCP/IP packets pass through between the test client and server.

## City of Seattle's deploy specific issues<a id="sec-1-6" name="sec-1-6"></a>

-   should "HTTPS only" be the rule as the White House is currently advocating?

## Out of scope for v1.x<a id="sec-1-7" name="sec-1-7"></a>

### Heat maps<a id="sec-1-7-1" name="sec-1-7-1"></a>

A heat map would be nice, once there is sufficient data. Leaflet does have facilities for heat maps:

-   <https://www.mapbox.com/mapbox.js/example/v1.0.0/leaflet-heat/>

But again, it might be something for later when there is enough data to have a smooth heat map.
Nonetheless, it is not critical or base simplicity so it is off the list for 1.0.x.
If things go amazingly well, perhaps this could be a stretch goal. 

### Containerization<a id="sec-1-7-2" name="sec-1-7-2"></a>

Post 1.0.x the code will be segregated into containerizable components suitable for
deployment via Docker.  A Dockerized architecture is a good target for
maximizing re-deployability, which also encourages [a microservices
architecture](http://martinfowler.com/articles/microservices.html), which is a natural fit for this project wherein a SEANetMap server has to work with M-Lab's separate servers over HTTP.

It would be nice to do this for 1.0.x but time is very tight so there will have to be a refactorization later.
This actually is not such a bad thing because the project is so nascent that the structure is still being explored.
Long term though this is a goal.

### User registration<a id="sec-1-7-3" name="sec-1-7-3"></a>

The first public release of the software for deployment via Seattle is explicitly to not have user registration.
This is a defensive stance regarding 

Registration should be possible with various levels of anonymity, and users should be able to identify themselves more AND less later if they wish.

Registration enables a user to run multiple tests over time across
multiple session and the site will be able to show the user a time
series plot of their test results.

Various features include:

-   Allow completely anonymous use of the site
    -   Anonymous must be a clear option
    -   Opt-in for any PII must be very explicit
-   Enable users to register via an email address
-   Allow users to login using existing external OAuth credentials, such as
    -   github: <http://wplift.com/login-wordpress-using-github>
    -   Reddit: <http://www.sanwebe.com/2014/11/creating-reddit-login-button-in-php>
    -   of course other, more mainstream social networks
-   Have a "Remember me on this computer" toggle
    -   Have text making it clearn what "anonymous but remembered" means

### Hosting of map data<a id="sec-1-7-4" name="sec-1-7-4"></a>

Eventually, if this take off there will be a lot of map tiles getting loaded from somewhere.
If that is to continue and to happen in a performant way, that will have to be paid for.
That means either having an account with, say, [Mapbox](https://www.mapbox.com/) or hosting the tiles on City infrastructure (even if that is realized via an external infrastructure provider such as AWS).
(Arguably, any city hosting its own map services seems like a sane idea but that is completely out scope now and forever.)
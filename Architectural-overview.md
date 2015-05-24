<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. SEANetMap: Architecture</a>
<ul>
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

![img](https://github.com/codeforseattle/seanetmap/blob/master/docs/images/over-the-net.jpg)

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

![img](https://github.com/codeforseattle/seanetmap/blob/master/docs/images/backend-1.jpg)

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


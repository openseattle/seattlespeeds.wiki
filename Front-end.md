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

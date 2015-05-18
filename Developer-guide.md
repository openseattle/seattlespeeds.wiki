<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. SEANetMap: Developer guide</a>
<ul>
<li><a href="#sec-1-2">1.2. Introduction</a></li>
<li><a href="#sec-1-3">1.3. Status</a></li>
<li><a href="#sec-1-4">1.4. Geting started</a>
<ul>
<li><a href="#sec-1-4-1">1.4.1. The main README</a></li>
</ul>
</li>
<li><a href="#sec-1-5">1.5. M-Lab interfacing</a>
<ul>
<li><a href="#sec-1-5-1">1.5.1. Geting started with M-Lab</a></li>
<li><a href="#sec-1-5-2">1.5.2. bq2geojson</a></li>
<li><a href="#sec-1-5-3">1.5.3. Telescope</a></li>
</ul>
</li>
</ul>
</li>
</ul>
</div>
</div>


# SEANetMap: Developer guide<a id="sec-1" name="sec-1"></a>

## Introduction<a id="sec-1-2" name="sec-1-2"></a>

SEANetMap is a pretty vanilla Node app that can be setup painlessly
via the regular \`git clone\` followed by \`npm install\`.

If you want to actually run real queries against M-Lab's data in
Google's cloud, then some extra setup work is required (see 1.5). 

Nontheless, it is a goal of this developer on-ramping document to
provide developers an initial process which does not require extra
work beyond the above mentioned steps. This is accomplished by mocking
M-Lab with test doubles. These test doubles also come into play while
running isolated unit tests via Mocha et alia.

The above also implies that you can simply do a \`git clone\` followed
by a \`npm install\` and start hacking away at will without fear of
disturbing anything in production servers.

## Status<a id="sec-1-3" name="sec-1-3"></a>

Currenty parts of this document are ahead of reality. When that is the
case that fact will be clearly denoted in the text. 

The following is an overview of the actual state of the (intended) process as described in this
document.

## Geting started<a id="sec-1-4" name="sec-1-4"></a>

### The main README<a id="sec-1-4-1" name="sec-1-4-1"></a>

As is the style with such GitHub hosted open source projects, there is a minimalist, terse set of instruction for "Getting started developing" on [the main README.md](https://github.com/codeforseattle/seanetmap/blob/master/README.md#getting-started) page.
Those instructions are for a standard git-clone-and-init process for a Node.js project. They are as follows: From the command line

-   \`git clone\` the repo: <https://github.com/codeforseattle/seanetmap.git>
-   \`cd\` into the repo just copied
-   \`npm install\` to install all of the necessary dependencies
-   \`./setup-db.js\` to create a sqlite database in \`db/\`
-   \`node server\` to start the Node.js server
-   in a browser visit <http://localhost:8000>

## M-Lab interfacing<a id="sec-1-5" name="sec-1-5"></a>

The main "reference" page for M-Lab information in this wiki is [MLab](https://github.com/codeforseattle/seanetmap/wiki/MLab) (sorry, no dashes allowed in GitHub page names).
This document covers getting M-Lab services and code up and running in SEANetMap.

There are two code repositories from M-Lab that are interesting for the
purposes of the SEANetMap server acting as a client to M-Lab: bq2geojson and
Telescope. The former is Node code so it would seem to be a natural
fit for SEANetMap, while the latter is Python code but is more mature code,
lower level, and broader in scope. (It goes almost without saying that the
SEANetMap code running in the browser also interfaces with M-Lab when a 
net perf test is done but that is not the topic here in this section.)

It would seem that both might be used in the project, especially
because Brett Miller is doing some work in Python. But if you find
yourself needing some M-Lab client query machinery that neither
provides, please try to contribute to bq2geojson.

### Geting started with M-Lab<a id="sec-1-5-1" name="sec-1-5-1"></a>

The repository is set for a developer to work with data from M-Lab, without
having to go through the process of getting whitelisted for permission to 
access M-Lab's resources inside Google's BigQuery. In other words, there
are test data files in the repository which the testing process will use
rather than hitting BigQuery. This is good for developing without a net connection,
but more importantly it means faster tests. Those files are in
[\`test/data/m-lab-query-results\`](https://github.com/codeforseattle/seanetmap/tree/master/test/data/m-lab-query-results)

### bq2geojson<a id="sec-1-5-2" name="sec-1-5-2"></a>

<https://github.com/m-lab/bq2geojson>

> "A tool to (relatively) easily convert M-Lab BigQuery data into hexbinned GeoJSON files and files necessary to make functional maps.
> 
> "This is small Node.js application which aims to make it relatively
> easy for just about anyone to fetch M-Lab data from Google BigQuery
> and convert it into a format (GeoJSON) that is easily usable by
> mapping software, Leaflet in this particular case."

So, good that it is Node based, and it is very specific about what it does:
make GeoJSON from M-Lab queries. And it is already tested with
Leaflet, which the project uses.

The small catch is that: "You will also need to have the Google Cloud SDK installed."

1.  Command line interface

    From reading [the source](https://github.com/m-lab/bq2geojson/blob/master/index.js), the following can be determine:
    
    -   process.argv[0]: node or iojs
    -   process.argv[1]: index.js
    -   process.argv[2]: 4 digit year, required ('The first argument must be a year.')
    -   process.argv[3]: months, "Validate the month arguments passed, else populate months[] with 01-12."
        -   README.md: "You may also pass a series of months, with leading zeros for months with only one number (e.g., 01 03 08 11)"
    
    The CLI as is can only work within a single calendar year. Crossing New Year's Eve requires separate runs:
    
        // The year will never change for a given run, so loop through all the months
        // and use the year_month combination to determine which tables to query in
        // BigQuery, and also use it for the directory structure that gets created.
    
    An example year_month string would be 2015_01 = January 2015. Those strings are then
    substituted for the placeholder, TABLENAME, which can be found in the 2 query files
    in [the repo](https://github.com/m-lab/bq2geojson/tree/master/bigquery). These strings will also appear in the generated aggregate report maps, e.g.
    2015_01-seattle_council_districts.topojson

2.  The downloaded CSVs

    The BigQuery downloaded files are download.csv and upload.csv, one for each month.
    
    Here's the head of one upload.csv (these weigh in around 200Kb):
    
        latitude,longitude,upload_throughput
        44.85580062866211,-93.44080352783203,513.7450019704598
        37.4192008972168,-122.05740356445312,33.30774253284909
        44.85580062866211,-93.44080352783203,498.4177180555577
    
    Here's the head of a download.csv (2014_01.USA weighting in at 27M):
    
        latitude,longitude,download_throughput,rtt_average
        38.0,-97.0,15.156919808484712,217.20404411764707
        41.2307014465332,-96.1177978515625,51.68196745215808,228.30506058446187
        38.0,-97.0,1.0033897815333659,320.63157894736844
    
    It would seem there is some room to optimize this process.
    
    -   Do we really need that many digits?
    
    bq2geojson does have a cache mechanism:
    
        try {
                fs.statSync(path).isFile();
                console.log('* CSV file ' + path + ' already exists. Skipping ...'); 
                return fs.readFileSync(path, encoding='utf8');
        } catch(err) {
                if ( ! err.code == 'ENOENT' ) {
                        throw err;
                }
        }

3.  The query files

    There are two SQL-like query files that get sent to BigQuery, one for upload info (bq_upload-dist) and one for download data (bq_download-dist).
    The can be found in the repo at: <https://github.com/m-lab/bq2geojson/tree/master/bigquery>
    
    Both bq_upload-dist and bq_download-dist have a placeholder TABLENAME which bq2geojson will substitute while running. No need to manually manipulate that.
    
    Both bq_upload-dist and bq_download-dist have 3 (identical in each file) placeholder:
    
    -   '<country_code>'
    -   '<region_state>'
    -   '<city>'
    
    For the Seattle case those should be set as follows, manually once:
    
    -   '<country_code>' gets set to 'USA'
    -   '<region_state>' gets set to 'WA'
    -   '<city>'gets set to 'Seattle'
    
    So originally then end of bq_download-dist looks like:
    
             web100_log_entry.snap.SndLimTimeSnd) < 3600000000
        AND connection_spec.client_geolocation.country_code3 = '<country_code>'
        AND connection_spec.client_geolocation.region = '<region_state>'
        AND connection_spec.client_geolocation.city = '<city>'
    
    Which should be set to:
    
            web100_log_entry.snap.SndLimTimeSnd) < 3600000000
        AND connection_spec.client_geolocation.country_code3 = 'USA'
        AND connection_spec.client_geolocation.region = 'WA'
        AND connection_spec.client_geolocation.city = 'Seattle'
    
    Do the same for bq_upload-dist.
    
    If you look at the code, you will find this:
    
        var downQuery = fs.readFileSync('bigquery/bq_download', encoding='utf8')
                .replace('TABLENAME', subDir);
        var upQuery = fs.readFileSync('bigquery/bq_upload', encoding='utf8')
                .replace('TABLENAME', subDir);
    
    Point is the files should be renamed to bq_upload and bq_download.

### Telescope<a id="sec-1-5-3" name="sec-1-5-3"></a>

**[Neither bq2geojson nor telescope have yet been worked with for SEANetMap]**

Specifically, that means using
the Python library Telescope written by M-Lab. As per its [README](https://github.com/m-lab-tools/telescope/blob/master/README.md):

> Telescope requires the user to have a Google account with at least one project in Google Developer Console.

<https://github.com/m-lab-tools/telescope>
Telescope is a Python library by M-Lab for querying their Google BigQuery datastore.

-   This could be a way SEANetMap gets data out of M-Lab and stored locally.

There are tools for Node to work with Python code, so the bridge could be made:

-   <https://www.npmjs.com/package/python-shell>
-   <http://ianhinsdale.com/code/2013/12/08/communicating-between-nodejs-and-python/>


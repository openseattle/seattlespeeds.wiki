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
disturbing anything in produciton servers.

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

The main "reference" page for M-Lab information in this wiki is [MLab](https://github.com/codeforseattle/seanetmap/wiki/MLab) (no dashes allowed in GitHub page names).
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
At its core SEANetMap is a NodeJS application.
In this diagram broadbandtogether.com is simply a dummy deploy site; SEANetMap will be deployed many places, including firstly by the City of Seattle.
In production deploy contexts NodeJS apps live behind reverse proxies, which in this diagram is nginx but other things can be used.
SEANetMap serves up the user experience via a web server front end.

![img](https://github.com/codeforseattle/seanetmap/blob/master/docs/images/backend-1.jpg)


## Scheduled tasks
Behind the scenes worker task (called services) are scheduled to run. The two primary ones at this time are: [[bq2geojson]] and Brett Millers route builder.


### Brett Miller's route mapper
- This is python code

Both of the above hit M-Lab for data, one for routes and one for network performance results.

## Web server
- The web app is NodeJS-based.
- The main framework is Express.
- Static content should be hosted on a CDN.
  - Currently any dependency with code in a CDN is to be leveraged. E.g. bootstrap, jQuery
- There should be a front (nginx or AWS machinery) and a Node supervisor.
- There should be logging (via Bunyan to DTrace if SmartOS)

## Lookup service provider based on client IP
- MaxMind's machinery can determine the provider ID by the client's IP. See https://www.maxmind.com/en/geoip-demo
- The NodeJS code for this is: <https://github.com/runk/node-maxmind>
    
With node-maxmind determining the provider is literally a one-liner:
```    
// Internet Service Provider (ISP) lookup
maxmind.init('/path/to/GeoISP.dat');
var org = maxmind.getIsp('66.6.44.4');
```    
### Aside: DNS names provide clues
In case anyone cares, DNS names can also provide hints as to the provider (SEANetMap does not do that).
For example, although the following is not M-Lab related, consider this output from a [mtr](http://www.bitwizard.nl/mtr/):
```        
1. qwestmodem.domain.actdsltmp          0.0%    20    3.4   3.8   1.8   9.5   2.5
2. tukw                                 0.0%    20   24.4  28.8  22.8  75.4  13.2
3. tukw                                 0.0%    20   23.7  24.9  22.2  40.2   3.9
4. sea-edge-12.inet.qwest.net           0.0%    19   26.9  25.4  23.1  29.6   1.6
5. 63-158-222-114.dia.static.qwest.net  0.0%    19   23.6  24.4  22.7  28.7   1.4
6. 66.249.94.212                        0.0%    19   26.4  28.2  23.1  68.8  10.9
7. 216.239.51.159                       0.0%    19   23.3  24.2  22.7  27.7   1.3
8. clients4.google.com                  0.0%    19   28.7  24.7  23.2  30.7   2.0
```        
Point being, from the "qwest" info from DNS, this is a CenturyLink customer. It would be very nice to pre-set a users ISP details based on such trivial look-up conclusions.

## SEANetMap data store
### Status
- This is rather undefined at this time.
- A SQLite database is initialized but it is not known at this time what is being done with it, if anything.
- Main issue currently is [codeforseattle/seanetmap#4](https://github.com/codeforseattle/seanetmap/issues/4).
- [per-nilsson is on this front](https://github.com/codeforseattle/seanetmap/issues/4#issuecomment-95782804): "I'll take this on. Will store JSON in a text column in a sqlite database for now."
- Currently, there is a minimal database:  essentially just one table for storing JSON of test
-  [seanetmap/setup-db.js(https://github.com/codeforseattle/seanetmap/blob/b4e1cf173427f428f6d0d87d39fb5e864c1e3a23/setup-db.js)
```        
dbConnection.run('CREATE TABLE test_results (json_data TEXT, ip_address TEXT, created_at TEXT)');
```        
-  As of 2015-04-23, DB set up is documented in [the README](https://github.com/codeforseattle/seanetmap/commit/bede4f73689d165e239fc31fad0655fc0e42e814).
    
### Possible directions
- Might be PostgreSQL eventually but sqlite at this time
  - http://postgis.net/
  - Sounds like this is what M-Lab is using 
- Mongo is used for this as well, although recent releases of PostgreSQL make it less important.
- We really don't know what data will be stored beyond what M-Lab keeps. They intentionally do not store PII, while that may not be a concern in this project, especially if we **very clearly** ask the citizens for permission to store PII.

## M-Lab interfacing
There are two pieces of technology from M-Lab that are interesting for the purposes of SEANetMap acting as a client to M-Lab: [[bq2geojson]] and Telescope.  The former is Node code so it would seem to be a natural fit for SEANetMap, while the latter is Python code but is more mature code, lower level, and broader in scope. It would seem that both will be used.
    
### Telescope
- https://github.com/m-lab-tools/telescope
- Telescope is a Python library by M-Lab for querying their Google BigQuery datastore.
- This could be a way SEANetMap gets data out of M-Lab and stored locally.
- There are tools for Node to work with Python code, so the bridge could be made:
  - <https://www.npmjs.com/package/python-shell>
  - <http://ianhinsdale.com/code/2013/12/08/communicating-between-nodejs-and-python/>

## M-Lab services
The project's wiki already has [a page of M-Lab related information (https://github.com/codeforseattle/seanetmap/wiki/MLab), which will not be repeated in this document since this document itself is to eventually be a page in that wiki.
    
SEANetMap is only a client of M-Lab's data. It does not tightly integrate with M-Lab servers and data store.  NDTP tests are run against M-Lab server (for setting up and managing the test and pumping test data through pipes). The bulk of the test result data is stored in M-Lab.
    
SEANetMap stores additional information, linked to the tests, in its own datastore. This includes PII which is intentionally not gather by M-Lab for reason relating to privacy concerns in the context of intrusive governments in certain parts of the world.
    
### Notes on M-Lab DB schema
- https://github.com/m-lab/bq2geojson/blob/master/index.js#L160
- seems NDT results are stored in table by year_month
- M-Lab stores route information (Paris traceroute) gathered during the NDTP tests.
- This information includes identifying information of the various routers that the TCP/IP packets pass through between the test client and server.

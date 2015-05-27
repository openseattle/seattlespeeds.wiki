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

## M-Lab IT-VM status
- M-Lab is completing work on an easily deployable virtual machine to provide a stable platform for ingesting data from Big Query into a Postgres data store and provide a web API to back visualizations and content. 
- This VM will become part of an "M-Lab Integration Toolkit", and thus we will refer to this sub-project as the M-Lab Integration Toolkit VM (M-Lab IT-VM).
- The M-Lab IT-VM is intended as a portable, configurable, postgres backed VM, allowing M-Lab partners to easily deploy a web portal showing M-Lab data and provide their audiences with test integrations and data visualizations.
- M-Lab is tracking this sub-project here: https://github.com/dwins/piecewise

**A basic feature list includes:**
* Setup scripts based on an Ansible "playbook" that prepares a Postgres database and python webserver on a single machine. (completed)
* An accompanying Vagrant configuration file automates the creation of a local virtual machine using the playbook. (completed)
* Data collection is based on a configuration file which includes the region where data should be collected, Google API account, etc.
* Python module called 'piecewise.' is doing the heavy lifting of data collection, aggregation, and statistics. 

### Status
* Completed configurability work with example configuration
* Building on configurability infrastructure, refactored web API for extensibility - no new web code should be needed for statistics that are added in the future.
* Mostly finished median calculation 
* Began work on Maxmind ISP identification.
* VM created to publish a test instance and coordinate integration of SEAnet work

### Piecewise
Piecewise defines an "Aggregate" concept which represents a statistic such that the computed statistics over subpopulations can be combined to get the same statistic computed over the combined population.  \For example, if we have the minimum RTT aggregated by minute, we can find the hourly minimum by considering only the minutely values. Piecewise uses these aggregate definitions to fetch values from BigQuery (via an API account), insert the aggregated results into Postgres, and then combine them on the fly when querying.
* Piecewise has been tested with minimum RTT and average RTT statistics. 
* Piecewise has two executable modules (piecewise.ingest and piecewise.query) which have been use for ad-hoc testing
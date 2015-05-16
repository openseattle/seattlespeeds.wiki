<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. SEANetMap: Deployment guide</a>
</li>
<li><a href="#sec-1-2">1.2. Introduction</a></li>
<li><a href="#sec-1-3">1.3. To do</a></li>
<li><a href="#sec-1-4">1.4. Continuous Integration</a></li>
<li><a href="#sec-1-5">1.5. Deploy targets</a>
<ul>
<li><a href="#sec-1-5-1">1.5.1. Developer's dev machine</a></li>
<li><a href="#sec-1-5-2">1.5.2. NPM</a></li>
<li><a href="#sec-1-5-3">1.5.3. AWS</a></li>
<li><a href="#sec-1-5-4">1.5.4. DigitalOcean</a></li>
<li><a href="#sec-1-5-5">1.5.5. OpenStack</a></li>
</ul>
</li>
<li><a href="#sec-1-6">1.6. Continuous Deployment</a></li>
<li><a href="#sec-1-7">1.7. nginx</a></li>
<li><a href="#sec-1-8">1.8. Deploying on Amazon Web Services</a></li>
<li><a href="#sec-1-9">1.9. Deploy destination independent info</a></li>
</ul>
</li>
</ul>
</div>
</div>


# SEANetMap: Deployment guide<a id="sec-1" name="sec-1"></a>

## Introduction<a id="sec-1-2" name="sec-1-2"></a>

Of the four documents in this set, this is the least well developed.

## To do<a id="sec-1-3" name="sec-1-3"></a>

-   all app statics should go on Amazon's CDN
-   Travis will deploy to AWS S3.
    -   CI/CD on Travis and Sauce
        -   <https://travis-ci.org/>
        -   <http://docs.travis-ci.com/user/gui-and-headless-browsers/>
        -   <https://saucelabs.com/opensauce/>

## Continuous Integration<a id="sec-1-4" name="sec-1-4"></a>

-   At this time there is none.
-   Travis is the way to go with open source projects as they provide a quality service for free (while surreptitiously training an army of sales people, as evidenced by this text).
-   [Suace Labs and Travis work together](http://docs.travis-ci.com/user/gui-and-headless-browsers/)

> "Sauce Labs provides a Selenium cloud with access to more than 170 different device/OS/browser combinations. If you have browser tests that use Selenium, using Sauce Labs to run the tests is very easy. First, you need to sign up for their service (it's free for open source projects)."

## Deploy targets<a id="sec-1-5" name="sec-1-5"></a>

### Developer's dev machine<a id="sec-1-5-1" name="sec-1-5-1"></a>

Core NodeJS machinery has to work out of the box. This includes:

-   "Out of box means after \`nmp install\`

### NPM<a id="sec-1-5-2" name="sec-1-5-2"></a>

-   NOT FIRST: but we should have publish to the NPM network so that a developer can just

\`nmp install seanetmap

-   As, is a developer can do a "git clone-less" install via

\`npm install codeforseattle/seanetmap &#x2013;save\`
Which under the hood will go fetch and install that which is at <https://github.com/codeforseattle/seanetmap.git>
i.e. it's pretty much the same thing, but we will want to publish to npm eventually

### AWS<a id="sec-1-5-3" name="sec-1-5-3"></a>

### DigitalOcean<a id="sec-1-5-4" name="sec-1-5-4"></a>

Code for Seattle seems to have some resources available for deploying to Droplets on DigitalOcean.
This will need to be a tested deploy target.

### OpenStack<a id="sec-1-5-5" name="sec-1-5-5"></a>

## Continuous Deployment<a id="sec-1-6" name="sec-1-6"></a>

-   Travis will deploy the server to AWS deploy to S3
-   Live data will be in Amazon

## nginx<a id="sec-1-7" name="sec-1-7"></a>

-   site will want to have HTTPS
    -   ssl support requires openssl library
-   Along the lines of [A sample Docker workflow with Nginx, Node.js and Redis](http://anandmanisankar.com/posts/docker-container-nginx-node-redis-example/)

<https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-14-04>

## Deploying on Amazon Web Services<a id="sec-1-8" name="sec-1-8"></a>

Initially the deploy target will be AWS.
<http://broadbandtogether.com> 

-   <span class="timestamp-wrapper"><span class="timestamp">[2015-05-05 Tue]</span></span>Code for Seattle has a DigitalOcean account it seems. Tigue just went ahead and used AWS.
-   <span class="timestamp-wrapper"><span class="timestamp">[2015-05-07 Thu]</span></span> Brett Miller recommended [AWS | Elastic Load Balancing - Cloud Network Load Balancer](http://aws.amazon.com/elasticloadbalancing/) (I believe) or similar over nginx for growing the number of nodes working.

Eventually, it may well be that the City of Seattle will deploy the code
on some infrastucture of their own. Perhaps that is simply their AWS account.
This is actually a good thing as one of the goals is to have liberally 
licensed code that can be easily deploy in multiple contexts. So, let us call this beta testing.

## Deploy destination independent info<a id="sec-1-9" name="sec-1-9"></a>

Various issues need to be addressed whereever the code is deployed.

-   Supervisor, healthcheck, etc
    -   [Operating Node.js in Production](http://blog.risingstack.com/operating-node-in-production/)
        -   Forever, Supervisor, reverse proxy, load balancing
    -   [Ten Common Mistakes in Node.js Development | Toptal](http://www.toptal.com/nodejs/top-10-common-nodejs-developer-mistakes)
        -   \#1: auto restart/watch and auto reload
        -   \#10 supervisors: pm2, forever, nodemon, supervisor
-   Set up as a service
    -   service seanetmap start|stop|restart
    -   <https://www.digitalocean.com/community/tutorials/how-to-install-and-run-a-node-js-app-on-centos-6-4-64bit> 
        -   "I wouldn't advise using screen for long running processes of any kind (not just node). Check node-linux at <https://github.com/coreybutler/node-linux> (FD: I'm the author). It will generate an init.d script allowing your node process to be managed by the OS (like other daemons). For example, \`service my-node-app start|stop|restart\`.
-   Logging in app is via Bunyan which is storing info via DTrace
-   [How To Set Up a Node.js Application for Production on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-14-04) Good coverage of the basics.
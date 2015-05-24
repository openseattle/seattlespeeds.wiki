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

![Lambda in AWS Console](https://github.com/codeforseattle/seanetmap/blob/master/docs/images/aws-console.png)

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

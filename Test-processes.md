<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. SEANetMap: Test processes</a>
<ul>
<li><a href="#sec-1-2">1.2. Introduction</a></li>
<li><a href="#sec-1-3">1.3. Test system status</a></li>
<li><a href="#sec-1-4">1.4. Test tooling plan</a></li>
<li><a href="#sec-1-5">1.5. Test embedding</a></li>
<li><a href="#sec-1-6">1.6. Dev box local testing</a></li>
</ul>
</li>
</ul>
</div>
</div>


# SEANetMap: Test processes<a id="sec-1" name="sec-1"></a>

## Introduction<a id="sec-1-2" name="sec-1-2"></a>

This document describes the test processes for the SEANetMap project.
These processes are relevant for both [development](developer-guide.md) and [deployment](deployment-guide.md) context,
which is why the topic was broken out to its own document.

## Test system status<a id="sec-1-3" name="sec-1-3"></a>
Currently, there is not testing process at all. This means no isolated tests.  That means that following the above instructions will actually
hit M-Lab's servers.  Normally, that would give me a sense of vertigo:
"a dev hitting production servers without even any test? Oh, my."  In
this situation though, this is not such a big deal as M-Lab will have
yet another NDT test in their data store.  And since SEANetMap does
not have its own database yet, no junk is getting in "there."  Obviously,
this is not sustainable but it at least is not doing any real harm at
this time. This needs to change before SEANetMap actually has a database
that it is writing to.

Very quickly though the project needs to reach a level of process
maturity wherein a developer or test context can get a completely
local (no hitting remote servers while running) environment up and
running, with minimal effort.

As it is there is a SQLite database installed and initialize. Altough
it is not clear if much is actually going on in there. 

## Test tooling plan<a id="sec-1-4" name="sec-1-4"></a>

Test as a topic gets its own section as it is applicable in both dev-local-box and CI/CD context.

Goals:

-   No dev work persist noise to any production server.
-   Fast isolated unit tests that developers will actually use continually during development.
-   Test suites which can be used in CI/CD context (read: Travis and such)

First round:

-   Mocha for test suites of Node and in-browsers.
-   Karma to drive the Mocha tests into the browsers.
-   In-browser server mocking via [Sinon.JS](http://sinonjs.org/)
-   In Node, mocing via [Nock](https://github.com/pgte/nock).

Second round:

-   Database mocking
    -   For pure isolated unit test, need to mock data store in JavaScript.
    -   Not as critical as round one. Developers will hit the box-local SQLite database.
-   Full suite of isolated unit test, based on Mocha. Deployed in Travis.

## Test embedding<a id="sec-1-5" name="sec-1-5"></a>

-   Run the server and then load /test/embedder.html to test iframe embedding.

## Dev box local testing<a id="sec-1-6" name="sec-1-6"></a>

SEANetMap is a public open source project.
As such we want to have a friendly, welcoming culture.
In order to make that actual work in the context of producing quality software, 
there need to be sandboxes for developers and deployers to work safely in.

For developers that means have a completely isolated development environment.
This is not the case yet, as referred to in the previous section.
Isolated unit test are desirable (and a goal) but simply not hitting external servers
on the web during development would be very desirable. 

One on the main places where SEANetMap hits an external server is when NDT tests are
run. Also, the tests take some number of seconds. It would be very good to have a mock
of an M-Lab server. Isolated tests like this are also very fast (sub-second) and
as such developers actaully run them, and development proceeds at a quicker pace.

Such tooling would also be used in a CI/CD context.
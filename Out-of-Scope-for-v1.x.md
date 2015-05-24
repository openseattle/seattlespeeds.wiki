## Out of scope for v1.x<a id="sec-1-7" name="sec-1-7"></a>

The follow are interesting things that could be done. They are not being done for version 1.0. They may be taken up at a later date.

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
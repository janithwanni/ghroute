# Street Routing Functions

`router` initializes a GraphHopper router with a specific profile and
data sources.

`route` computes a route using the specified router.

`gh.profile` defines a new routing profile

`gh.profiles` lists the profiles configured for a router.

## Usage

``` r
router(osm.file, path = "graphhopper-cache", profiles = "car", open = TRUE,
       make.default = TRUE)

route(x, ...)
# S3 method for class 'matrix'
route(x, profile, times, alt=FALSE, output=c("matrix","sf","gh"),
             silent=FALSE, threads=1L, router=.default(), avoid=NULL, ...)
# Default S3 method
route(x, start.lon, end.lat, end.lon, ...)

gh.profile(name, vehicle = name, weighting = "fastest", turn.costs = FALSE)
gh.translation(locale)
```

## Arguments

- osm.file:

  string, path to the Open Street Map file used for routing

- path:

  string, path to the GraphHopper cache. If it doesn't exist the cache
  will be created when first used

- profiles:

  either a character vector or a list with one or more objects returned
  from `gh.profile()`. This determines the properties for the routing
  such as available means of transport, speeds, turn penalties etc.

- open:

  logical, if `TRUE` then the returned object can be used for routing.
  If `FALSE` then the cache is created and saved for later use, but no
  router is created for the current session.

- make.default:

  logical, if `TRUE` then the resulting router is used as the default
  router for subseqeunt operations

- x:

  object specifying the waypoints for the routes. See details for the
  supported input specifications.

&nbsp;

- start.lon:

  scalar numeric, longitude of the starting point

- end.lat:

  scalar numeric, latitude of the end point

- end.lon:

  scalar numeric, longitude of the end point

- profile:

  either a string or an object returned by `gh.profile()`. If not
  specified, defaults to the first profile configured for `router`

- output:

  desired output format: `"matrix"` for a matrix describing the paths,
  `"sf"` for a data frame with a `"sfc"` geometry column or `"gh"`
  GraphHoppe objects.

- times:

  optional, vector of start times for time-dependent routing (such as
  public transport)

- silent:

  logical, if `TRUE` then warnings (such as routing errors) are
  suppressed

- alt:

  logical, if `TRUE` then multiple alternative routes are included in
  the result is available, otherwise only the best route is reported in
  each case. Note that only the `"gh"` format supports multiple routes
  per query.

- threads:

  integer, number of parallel threads to use for the routing. For large
  matrices on private machines
  [`parallel::detectCores()`](https://rdrr.io/r/parallel/detectCores.html)
  or similar may make sense

- router:

  object returned from the `router()` function

- avoid:

  optional areas the routes must not pass through: an `sf`/`sfc` object
  of `POLYGON`/`MULTIPOLYGON` geometries (outer rings only; holes are
  ignored), or a character string in GraphHopper's `block_area` format
  (see Details). Every road segment touching one of the areas is
  blocked.

- name:

  string, name of the profile

- vehicle:

  string, mode of transport

- weighting:

  string, weighting type

- turn.costs:

  logical, whether to use turn costs

- locale:

  string, name of the language locale

- ...:

  parameters passed to methods

## Details

`router` must be called at least once to initialize the routing
parameters.

`gh.profile` defines a profile to be used in the router. Note that a new
cache must be built any time the profiles are changed.

`route` calculates one or more routes for each source/destination pair.
The matrix form requires a matrix with exactly 4 columns specifying
latitude and longitude of the start and end point respectiely. Each row
of the input matrix will have exactly one entry in the result.

The scalar (default) version is just a wrapper for
`matrix(c(start.lat, start.lon, end.lat, end.lon), 1)`. Note that due to
R method argument consistency requirements the first argument of the
default method is actually called `x` even though it would better be
named `start.lat`.

`avoid` routes around areas using GraphHopper's `block_area` request
hint. As a string, shapes are separated by `";"` and each shape is
`"lat,lon,radius"` (a circle, radius in metres), `"lat1,lon1,lat2,lon2"`
(a box) or `"lat1,lon1,lat2,lon2,lat3,lon3,..."` (a polygon). Blocked
routing cannot use the pre-computed contraction hierarchies, so each
route is computed one at a time with GraphHopper's flexible solver
(slower, `threads` is ignored). Routes whose start or end lies inside a
blocked area, or that are cut off by one, fail like any other
unsuccessful route.

`gh.translation` loads translation from GraphHopper for a given language
locale and return the corresponding Java object. `"en"` is always
guaranteed to exist, others depend on the GraphHopper installation.

## Value

`router` returns a router object.

`route`: the value depends on the `"output"` argument.

The `"matrix"` output is a matrix with columns `"lat"`, `"lon"` and
`"index"` where `"index"` is the row number in the input. Note that
routing errors may occur (e.g. if the endpoint is not near any roads) in
which case the corresponding row may not appear in the output. Use
`output="gh"` for comprehensive error reporting.

The `"sf"` output produces a data frame with a geometry column
representing the best path. It case of an error an empty line string is
used. Note that this output type requires the `sf` package.

The `"gh"` output produces an object of the class
[`GHRoutes`](GHRoutes.md) which holds the corresponding Java objects and
thus allows for explicit queries for different aspects of the routes
including the support for alternative routes.

`gh.translation` returns a Java object of the class
`com.graphhopper.util.TranslationMap`.

`gh.profile` returns a Java object of the class
`com.graphhopper.config.Profile`. Note that since it is a Java object it
can be modified by calling methods on it before passing it to `router`.

`gh.profiles` returns a data frame with the columns `name`, `vehicle`,
`weighting`, `turn.costs` and `default`.

## Author

Simon Urbanek

## Note

The `router()` uses the `rJava` package to perform the routing using the
GraphHopper Java classes. GraphHopper may need significant amount of RAM
depending on the size of the map used. For larger maps it is recommended
to increase the amount of memory available to Java by setting the
`java.parameters` option *before* the first call to `router()`, e.g.:

`options(java.parameters="-Xmx8g")`

will allow Java to use up to 8Gb of memory. Note that the amount of Java
memory cannot be changed once Java is initialized, so if you load any
other R package which uses Java it may have already limited the memory
usage, so either setting the option early or starting the router first
is a good option.

The functions above are a very thin API over GraphHopper Java classes.
It is possible to create more complex routing constraints by using the
Java classes directly. For example, the `gh.profile` function returns an
object of the class `com.graphhopper.config.Profile` which can be
further mutated before passing it to the router. It corresponds directly
to the `profiles:` section of the YAML config files in the GraphHopper
documentation. By default all entries in `profiles` are also
automatically added to the contraction hierarchies (see `profiles_ch:`
section and `com.graphhopper.config.CHProfile`).

## See also

[`GHRoutes`](GHRoutes.md), [`gh.instructions`](gh.instructions.md),
[`gh.profiles`](gh.profiles.md)

## Examples

``` r
dst <- tempfile("osm", fileext=".pbf")
cache <- tempfile("router-cache")

## download OSM map of the Maldives
download.file("https://download.geofabrik.de/asia/maldives-latest.osm.pbf", dst, mode="wb")

library(ghroute)
## create router for the Maldives with defaults car and fastest
router(dst, cache)
#> [1] "Java-Object{nz.urbanek.RGH.GHRouter@49dc7102}"

## compute single route between two points
rt = route(4.1731, 73.5050, 4.1760, 73.5175)

## by default the result is a lat/lon matrix
str(rt)
#>  num [1:23, 1:2] 4.17 4.17 4.17 4.17 4.17 ...
#>  - attr(*, "dimnames")=List of 2
#>   ..$ : NULL
#>   ..$ : chr [1:2] "lat" "lon"

par(mar=rep(0,4))
plot(rt[,2], rt[,1], ty='l', asp=1/cos(4.2/180*pi))


## it is also possible to compute multiple different
## routes by supplying a start-end matrix
m = matrix(c( 4.1731, 73.5050,  4.1760, 73.5175,
              4.1731, 73.5050,  4.2120, 73.5420,
             -0.6930, 73.1560, -0.6050, 73.0880),,4,TRUE)

## the result is a big matrix with "index" column
## refering to the input row
rts = route(m)

str(rts)
#>  num [1:250, 1:3] 4.17 4.17 4.17 4.17 4.17 ...
#>  - attr(*, "dimnames")=List of 2
#>   ..$ : NULL
#>   ..$ : chr [1:3] "lat" "lon" "index"

## it is possible to split the result into a list of
## matrices - each for one input row
res = rts2list(rts, nrow(m))
str(res)
#> List of 3
#>  $ : num [1:23, 1:3] 4.17 4.17 4.17 4.17 4.17 ...
#>   ..- attr(*, "dimnames")=List of 2
#>   .. ..$ : NULL
#>   .. ..$ : chr [1:3] "lat" "lon" "index"
#>  $ : num [1:68, 1:3] 4.17 4.17 4.17 4.17 4.17 ...
#>   ..- attr(*, "dimnames")=List of 2
#>   .. ..$ : NULL
#>   .. ..$ : chr [1:3] "lat" "lon" "index"
#>  $ : num [1:159, 1:3] -0.69 -0.69 -0.69 -0.69 -0.69 ...
#>   ..- attr(*, "dimnames")=List of 2
#>   .. ..$ : NULL
#>   .. ..$ : chr [1:3] "lat" "lon" "index"

plot(rts[,2], rts[,1], ty='n', asp=1/cos(4.2/180*pi))
for (o in res) lines(o[,2], o[,1])


## if you have sf package, you can get sfc instead:
have.sf <- requireNamespace("sf", quietly=TRUE)
if (have.sf) {
  rts = route(m, output="sf")
  print(rts)
  plot(rts$geometry)
}
#> Simple feature collection with 3 features and 2 fields
#> Geometry type: LINESTRING
#> Dimension:     XY
#> Bounding box:  xmin: 73.08796 ymin: -0.6901553 xmax: 73.54176 ymax: 4.212068
#> CRS:           NA
#>      time      dist                       geometry
#> 1 179.923  2225.555 LINESTRING (73.50491 4.1730...
#> 2 686.416  7919.656 LINESTRING (73.50491 4.1730...
#> 3 828.414 13303.847 LINESTRING (73.15535 -0.690...


## the maximum flexilibity is with "gh" output
rts = route(m, output="gh")

rts
#> GHRoutes: 3 routing requests, 3 successful 0 failed.
#> GHPath of 23 points
#> GHPath of 68 points
#> GHPath of 159 points

rts[[1]]
#> GHPath of 23 points
#>           lat      lon
#> [1,] 4.173075 73.50491
#> [2,] 4.172918 73.50496
#> [3,] 4.172930 73.50481
#> [4,] 4.172004 73.50470
#> [...]

## turn-by-turn instructions as a data frame
gh.instructions(rts[[1]])
#> Turn-by-turn instructions: 13 steps, 2225.6 m, 179.9 s
#>    step sign        direction              street
#> 1     1    0         continue   Gulhazaaru Goalhi
#> 2     2    3 turn_sharp_right     Iskandharu Magu
#> 3     3   -2        turn_left     Hilaalee Hingun
#> 4     4   -2        turn_left              އަމީނީ މަގު
#> 5     5   -2        turn_left    Raiyvilaa Hingun
#> 6     6    2       turn_right  Lonuziyaaraiy Magu
#> 7     7   -2        turn_left    Moonlight Hingun
#> 8     8   -2        turn_left Abadhah Ufaa Hingun
#> 9     9    2       turn_right      Filigas Hingun
#> 10   10   -2        turn_left       Violet Hingun
#>                                     text   distance   time from to
#> 1        continue onto Gulhazaaru Goalhi   18.15148  2.178    1  2
#> 2  turn sharp right onto Iskandharu Magu   16.61700  1.994    2  3
#> 3         turn left onto Hilaalee Hingun  103.57300 12.428    3  4
#> 4                  turn left onto އަމީނީ މަގު 1286.17900 92.593    4  5
#> 5        turn left onto Raiyvilaa Hingun  137.92000 16.549    5  6
#> 6     turn right onto Lonuziyaaraiy Magu   36.72400  5.288    6  7
#> 7        turn left onto Moonlight Hingun  437.78700 26.264    7 18
#> 8     turn left onto Abadhah Ufaa Hingun   70.10300  8.412   18 19
#> 9         turn right onto Filigas Hingun   43.62900  5.235   19 20
#> 10          turn left onto Violet Hingun    8.03300  0.963   20 21
#> ... 3 more steps

## all routes at once, with sf geometries if sf is available
if (have.sf) print(gh.instructions(rts, geometry = "sf"))
#> Turn-by-turn instructions: 34 steps across 3 routes
#> Simple feature collection with 10 features and 11 fields
#> Active geometry column: geometry
#> Geometry type: LINESTRING
#> Dimension:     XY
#> Bounding box:  xmin: 73.5047 ymin: 4.170777 xmax: 73.51794 ymax: 4.175432
#> Geodetic CRS:  WGS 84
#>    route alt step sign        direction              street
#> 1      1   1    1    0         continue   Gulhazaaru Goalhi
#> 2      1   1    2    3 turn_sharp_right     Iskandharu Magu
#> 3      1   1    3   -2        turn_left     Hilaalee Hingun
#> 4      1   1    4   -2        turn_left              އަމީނީ މަގު
#> 5      1   1    5   -2        turn_left    Raiyvilaa Hingun
#> 6      1   1    6    2       turn_right  Lonuziyaaraiy Magu
#> 7      1   1    7   -2        turn_left    Moonlight Hingun
#> 8      1   1    8   -2        turn_left Abadhah Ufaa Hingun
#> 9      1   1    9    2       turn_right      Filigas Hingun
#> 10     1   1   10   -2        turn_left       Violet Hingun
#>                                     text   distance   time from to
#> 1        continue onto Gulhazaaru Goalhi   18.15148  2.178    1  2
#> 2  turn sharp right onto Iskandharu Magu   16.61700  1.994    2  3
#> 3         turn left onto Hilaalee Hingun  103.57300 12.428    3  4
#> 4                  turn left onto އަމީނީ މަގު 1286.17900 92.593    4  5
#> 5        turn left onto Raiyvilaa Hingun  137.92000 16.549    5  6
#> 6     turn right onto Lonuziyaaraiy Magu   36.72400  5.288    6  7
#> 7        turn left onto Moonlight Hingun  437.78700 26.264    7 18
#> 8     turn left onto Abadhah Ufaa Hingun   70.10300  8.412   18 19
#> 9         turn right onto Filigas Hingun   43.62900  5.235   19 20
#> 10          turn left onto Violet Hingun    8.03300  0.963   20 21
#>                          geometry                     point
#> 1  LINESTRING (73.50491 4.1730... POINT (73.50491 4.173075)
#> 2  LINESTRING (73.50496 4.1729... POINT (73.50496 4.172918)
#> 3  LINESTRING (73.50481 4.1729...  POINT (73.50481 4.17293)
#> 4  LINESTRING (73.5047 4.17200...  POINT (73.5047 4.172004)
#> 5  LINESTRING (73.51624 4.1707... POINT (73.51624 4.170777)
#> 6  LINESTRING (73.51635 4.1720... POINT (73.51635 4.172012)
#> 7  LINESTRING (73.51668 4.1719... POINT (73.51668 4.171987)
#> 8  LINESTRING (73.51794 4.1749...  POINT (73.51794 4.17496)
#> 9  LINESTRING (73.51731 4.175,...    POINT (73.51731 4.175)
#> 10 LINESTRING (73.51736 4.1753...  POINT (73.51736 4.17539)
#> ... 24 more steps

## profiles configured for the default router
gh.profiles()
#>   name vehicle weighting turn.costs default
#> 1  car     car   fastest      FALSE    TRUE

## clean up
unlink(c(dst, cache), TRUE, FALSE, FALSE)
```

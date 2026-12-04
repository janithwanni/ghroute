# Getting started with ghroute

**ghroute** computes street routes in R using the
[GraphHopper](https://www.graphhopper.com/) routing engine and
[OpenStreetMap](https://www.openstreetmap.org) (OSM) data. GraphHopper
runs inside your R session through rJava, so there is no web API, key or
server to set up.

This vignette covers:

1.  installing ghroute and its Java requirements,
2.  building a router from an OSM extract,
3.  computing single and batch routes,
4.  the three output formats,
5.  routing profiles, alternative routes and turn-by-turn instructions.

## Installation

ghroute requires **Java 8 or newer** and the **rJava** package.

``` r

# 1. Install a JDK (e.g. from https://adoptium.net/), then on macOS/Linux run
#    `R CMD javareconf` in a terminal so R can find it.

# 2. Install and test rJava
install.packages("rJava")
rJava::.jinit()

# 3. Install ghroute
# install.packages("remotes")
remotes::install_github("janithwanni/ghroute")

# Optional: route output as simple features
install.packages("sf")
```

If [`rJava::.jinit()`](https://rdrr.io/pkg/rJava/man/jinit.html) fails,
R is not finding your Java installation; rerun `R CMD javareconf` and
reinstall rJava from source.

### Java memory

GraphHopper keeps the routing graph in memory. Small regions (a city or
a small country) work with the defaults; for large countries or
continents, give Java more memory. This must happen **before Java
starts**, i.e. before the first call to
[`router()`](../reference/router.md) or before loading any other package
that uses Java:

``` r

options(java.parameters = "-Xmx8g")  # allow Java up to 8 GB
library(ghroute)
```

## Getting map data

Routing works on an OSM extract in `.osm.pbf` format.
[Geofabrik](https://download.geofabrik.de/) offers extracts for
continents, countries and many sub-regions. We use the Maldives here
because it is small (about 4 MB).

``` r

library(ghroute)

options(timeout = 600)  # the default 60 s download timeout is often too short
pbf <- file.path(tempdir(), "maldives-latest.osm.pbf")
if (!file.exists(pbf))
  download.file("https://download.geofabrik.de/asia/maldives-latest.osm.pbf",
                pbf, mode = "wb", quiet = TRUE)
```

## Creating a router

[`router()`](../reference/router.md) imports the map and builds a
routing graph, which it stores in a cache directory:

``` r

cache <- file.path(tempdir(), "gh-cache-maldives")
router(pbf, cache)
```

The first call can take from seconds (small regions) to many minutes
(large countries). After that, calling
[`router()`](../reference/router.md) with the same `path` loads the
existing cache, which is fast. Keep the cache somewhere permanent if you
will route on the same map again.

By default the router uses one profile, `"car"`, with the `"fastest"`
weighting, and becomes the *default router* used by
[`route()`](../reference/router.md).

> **Note:** the cache is tied to the profiles it was built with. If you
> change `profiles`, use a new cache directory (or delete the old one).

## Computing routes

### A single route

Pass the start latitude and longitude, then the end latitude and
longitude:

``` r

rt <- route(4.1731, 73.5050, 4.1760, 73.5175)
str(rt)
#>  num [1:23, 1:2] 4.17 4.17 4.17 4.17 4.17 ...
#>  - attr(*, "dimnames")=List of 2
#>   ..$ : NULL
#>   ..$ : chr [1:2] "lat" "lon"
```

The result is a matrix of points along the route. Note the column order:
**latitude first**, then longitude.

We can draw it on an interactive map with the
[leaflet](https://rstudio.github.io/leaflet/) package (note that leaflet
takes longitude and latitude as separate arguments):

``` r

library(leaflet)

leaflet() %>%
  addProviderTiles("Esri.WorldStreetMap") %>%
  addPolylines(lng = rt[, "lon"], lat = rt[, "lat"], weight = 4) %>%
  addCircleMarkers(lng = rt[c(1, nrow(rt)), "lon"],
                   lat = rt[c(1, nrow(rt)), "lat"],
                   radius = 5, color = c("darkgreen", "darkred"),
                   label = c("start", "end"))
```

### Many routes at once

To route many origin–destination pairs, pass a matrix with four columns:
`lat1, lon1, lat2, lon2`. Each row is one route.

``` r

m <- matrix(c( 4.1731, 73.5050,  4.1760, 73.5175,   # across Malé
               4.1731, 73.5050,  4.2120, 73.5420,   # Malé -> Hulhumalé
              -0.6930, 73.1560, -0.6050, 73.0880),  # Gan -> Hithadhoo (Addu)
            ncol = 4, byrow = TRUE)

rts <- route(m)
head(rts)
#>           lat      lon index
#> [1,] 4.173075 73.50491     1
#> [2,] 4.172918 73.50496     1
#> [3,] 4.172930 73.50481     1
#> [4,] 4.172004 73.50470     1
#> [5,] 4.170777 73.51624     1
#> [6,] 4.172012 73.51635     1
```

All routes are returned in one matrix; the `index` column gives the
input row each point belongs to.
[`rts2list()`](../reference/rts2list.md) splits it into one matrix per
input row (with `NULL` for routes that failed):

``` r

paths <- rts2list(rts, nrow(m))
sapply(paths, nrow)
#> [1]  23  68 159
```

Each path can be added to a leaflet map as its own line. A leaflet map
zooms to fit everything on it, and the third route (in Addu) is about
500 km south of the other two, so we map only the two Malé routes:

``` r

cols <- c("#1b9e77", "#d95f02", "#7570b3")
male <- 1:2  # rows of `m` in the Malé area
map <- leaflet() %>% addProviderTiles("Esri.WorldStreetMap")
for (i in male)
  if (!is.null(paths[[i]]))
    map <- addPolylines(map, lng = paths[[i]][, "lon"],
                        lat = paths[[i]][, "lat"],
                        color = cols[i], weight = 4, opacity = 0.8,
                        label = paste("route", i))
map
```

### Parallel routing

For large batches, use several threads:

``` r

set.seed(1)
n <- 1000
big <- cbind(runif(n, 4.170, 4.180), runif(n, 73.502, 73.518),   # Malé
             runif(n, 4.205, 4.225), runif(n, 73.535, 73.545))  # Hulhumalé
system.time(route(big, silent = TRUE))
#>    user  system elapsed 
#>   2.280   0.022   0.724
system.time(route(big, silent = TRUE, threads = 4))
#>    user  system elapsed 
#>   0.822   0.008   0.212
```

`silent = TRUE` suppresses the warning issued when some routes cannot be
found (for example when a point is far from any road).

### Avoiding areas

`avoid` routes around areas such as a flooded street or a closed bridge.
Every road touching one of the areas is blocked. The simplest form is a
string in GraphHopper’s `block_area` format: here, a 60 m circle
(`"lat,lon,radius"`) around the middle of the first route.

``` r

mid <- rt[nrow(rt) %/% 2, ]
blk <- sprintf("%f,%f,60", mid["lat"], mid["lon"])
rt_avoid <- route(4.1731, 73.5050, 4.1760, 73.5175, avoid = blk)
c(usual = nrow(rt), avoiding = nrow(rt_avoid))
#>    usual avoiding 
#>       23       17
```

Boxes (`"lat1,lon1,lat2,lon2"`) and polygons
(`"lat1,lon1,lat2,lon2,lat3,lon3,..."`) work too; separate several
shapes with `";"`. With **sf**, polygons can be passed directly (holes
are ignored):

``` r

area <- sf::st_buffer(sf::st_sfc(sf::st_point(mid[c("lon", "lat")]), crs = 4326), 60)
rt_avoid <- route(4.1731, 73.5050, 4.1760, 73.5175, avoid = area)
```

``` r

leaflet() %>%
  addProviderTiles("Esri.WorldStreetMap") %>%
  addPolygons(data = area, color = "red", label = "blocked") %>%
  addPolylines(lng = rt[, "lon"], lat = rt[, "lat"], weight = 4,
               color = "grey", label = "usual") %>%
  addPolylines(lng = rt_avoid[, "lon"], lat = rt_avoid[, "lat"], weight = 4,
               label = "avoiding")
```

Blocked routing can’t use GraphHopper’s precomputed shortcuts, so it is
slower and `threads` is ignored. A route whose start or end is inside a
blocked area, or that is cut off by one, fails like any other
unsuccessful route.

## Output formats

The `output` argument controls what [`route()`](../reference/router.md)
returns.

### `"matrix"` (default)

A matrix of `lat`/`lon` points, plus an `index` column when several
routes are requested. This is the fastest and most compact format.
Failed routes simply have no rows.

### `"sf"`

A data frame with one row per input route containing the travel `time`
(in seconds), the distance `dist` (in metres) and a `geometry` column of
line strings. Failed routes get an empty line string. Requires the
**sf** package.

``` r

rts_sf <- route(m, output = "sf")
rts_sf
#> Simple feature collection with 3 features and 2 fields
#> Geometry type: LINESTRING
#> Dimension:     XY
#> Bounding box:  xmin: 73.08796 ymin: -0.6901553 xmax: 73.54176 ymax: 4.212068
#> CRS:           NA
#>      time      dist                       geometry
#> 1 179.923  2225.555 LINESTRING (73.50491 4.1730...
#> 2 686.416  7919.656 LINESTRING (73.50491 4.1730...
#> 3 828.414 13303.847 LINESTRING (73.15535 -0.690...

# travel time in minutes and distance in km
data.frame(minutes = rts_sf$time / 60, km = rts_sf$dist / 1000)
#>     minutes        km
#> 1  2.998717  2.225555
#> 2 11.440267  7.919656
#> 3 13.806900 13.303847
```

Coordinates are WGS 84 longitude/latitude. Set the CRS explicitly if you
want to combine the result with other spatial data:

``` r

sf::st_crs(rts_sf) <- 4326
```

With the CRS set, the sf object can be passed straight to leaflet, and
its columns used for labels:

``` r

leaflet(rts_sf[male, ]) %>%
  addProviderTiles("Esri.WorldStreetMap") %>%
  addPolylines(color = cols[male], weight = 4, opacity = 0.8,
               label = ~sprintf("%.0f min, %.1f km", time / 60, dist / 1000))
```

### `"gh"`

A `GHRoutes` object, which wraps the underlying GraphHopper Java
results. It behaves like a read-only list with one element per input row
and gives full access to GraphHopper’s API, including error details and
turn-by-turn instructions.

``` r

rts_gh <- route(m, output = "gh")
rts_gh
#> GHRoutes: 3 routing requests, 3 successful 0 failed.
#> GHPath of 23 points
#> GHPath of 68 points
#> GHPath of 159 points

p <- rts_gh[[2]]
p
#> GHPath of 68 points
#>           lat      lon
#> [1,] 4.173075 73.50491
#> [2,] 4.172918 73.50496
#> [3,] 4.172930 73.50481
#> [4,] 4.172004 73.50470
#> [...]
head(as.matrix(p))
#>           lat      lon
#> [1,] 4.173075 73.50491
#> [2,] 4.172918 73.50496
#> [3,] 4.172930 73.50481
#> [4,] 4.172004 73.50470
#> [5,] 4.170905 73.51504
#> [6,] 4.170007 73.51495
```

Each element is a `GHPath` whose `$path` field is a GraphHopper
`ResponsePath` Java object, so any of its methods can be called:

``` r

p$path$getDistance()   # metres
#> [1] 7919.656
p$path$getTime() / 1000 / 60   # minutes
#> [1] 11.44027
```

#### Turn-by-turn instructions

``` r

ins <- gh.instructions(p)
ins
#> Turn-by-turn instructions: 15 steps, 7919.7 m, 686.4 s
#>    step sign        direction            street
#> 1     1    0         continue Gulhazaaru Goalhi
#> 2     2    3 turn_sharp_right   Iskandharu Magu
#> 3     3   -2        turn_left   Hilaalee Hingun
#> 4     4   -2        turn_left            އަމީނީ މަގު
#> 5     5    2       turn_right   Moonimaa Hingun
#> 6     6   -3  turn_sharp_left        ބޮޑުތަކުރުފާނު މަގު
#> 7     7   -7        keep_left                  
#> 8     8    2       turn_right                  
#> 9     9    2       turn_right    Reethigas Magu
#> 10   10    6       roundabout    Reethigas Magu
#>                                              text   distance    time from to
#> 1                 continue onto Gulhazaaru Goalhi   18.15148   2.178    1  2
#> 2           turn sharp right onto Iskandharu Magu   16.61700   1.994    2  3
#> 3                  turn left onto Hilaalee Hingun  103.57300  12.428    3  4
#> 4                           turn left onto އަމީނީ މަގު 1152.59900  82.977    4  5
#> 5                 turn right onto Moonimaa Hingun  100.29300  12.035    5  6
#> 6                 turn sharp left onto ބޮޑުތަކުރުފާނު މަގު 1671.76700 133.738    6 18
#> 7                                       keep left   52.66800   3.160   18 21
#> 8                                      turn right 3641.64400 271.583   21 57
#> 9                  turn right onto Reethigas Magu  429.33100  61.821   57 60
#> 10 At roundabout, take exit 2 onto Reethigas Magu  222.98400  31.061   60 63
#> ... 5 more steps
```

[`gh.instructions()`](../reference/gh.instructions.md) returns one row
per step with the sign, a snake-case `direction`, street, localized
`text`, distance in metres, time in seconds and the `from`/`to` point
indices. It also works on a whole `GHRoutes` result, where `route` and
`alt` identify the input row and alternative:

``` r

ins_all <- gh.instructions(rts_gh)
ins_all
#> Turn-by-turn instructions: 34 steps across 3 routes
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
#> ... 24 more steps
```

With the `sf` package, per-step lines and maneuver points can be added:

``` r

ins_sf <- gh.instructions(rts_gh, geometry = "sf")
ins_sf[, c("route", "step", "direction", "distance")]
#> Simple feature collection with 34 features and 4 fields (with 3 geometries empty)
#> Geometry type: LINESTRING
#> Dimension:     XY
#> Bounding box:  xmin: 73.08796 ymin: -0.6901553 xmax: 73.54176 ymax: 4.212068
#> Geodetic CRS:  WGS 84
#> First 10 features:
#>    route step        direction   distance                       geometry
#> 1      1    1         continue   18.15148 LINESTRING (73.50491 4.1730...
#> 2      1    2 turn_sharp_right   16.61700 LINESTRING (73.50496 4.1729...
#> 3      1    3        turn_left  103.57300 LINESTRING (73.50481 4.1729...
#> 4      1    4        turn_left 1286.17900 LINESTRING (73.5047 4.17200...
#> 5      1    5        turn_left  137.92000 LINESTRING (73.51624 4.1707...
#> 6      1    6       turn_right   36.72400 LINESTRING (73.51635 4.1720...
#> 7      1    7        turn_left  437.78700 LINESTRING (73.51668 4.1719...
#> 8      1    8        turn_left   70.10300 LINESTRING (73.51794 4.1749...
#> 9      1    9       turn_right   43.62900 LINESTRING (73.51731 4.175,...
#> 10     1   10        turn_left    8.03300 LINESTRING (73.51736 4.1753...
```

Each step’s line can be drawn on a map, here for the Malé → Hulhumalé
route (the routes in `m` are hundreds of kilometres apart, so we map one
at a time). Hover over a step or maneuver point to see its instruction:

``` r

steps <- ins_sf[ins_sf$route == 2, ]
step_cols <- colorNumeric("viridis", steps$step)  # dark = start, yellow = end

leaflet(steps) %>%
  addProviderTiles("Esri.WorldStreetMap") %>%
  addPolylines(color = ~step_cols(step), weight = 5, opacity = 0.9,
               label = ~text) %>%
  addCircleMarkers(data = steps$point, radius = 4, color = "black",
                   weight = 1, fillOpacity = 1, label = steps$text)
```

[`gh.translation()`](../reference/router.md) accepts other GraphHopper
locales such as `"de"` or `"fr"`; pass `locale =` to
[`gh.instructions()`](../reference/gh.instructions.md) to get localized
text.

## Routing profiles

A profile defines how routes are computed: the vehicle (`"car"`,
`"foot"`, `"bike"`, …), the weighting (`"fastest"` or `"shortest"`) and
whether turn costs are taken into account. Profiles are created with
[`gh.profile()`](../reference/router.md) and passed to
[`router()`](../reference/router.md). A character vector is shorthand
for profiles with default settings.

``` r

cache2 <- file.path(tempdir(), "gh-cache-maldives-multi")
router(pbf, cache2,
       profiles = list(gh.profile("car"),
                       gh.profile("car_short", vehicle = "car",
                                  weighting = "shortest"),
                       gh.profile("foot")))
```

The configured profiles can be inspected with
[`gh.profiles()`](../reference/gh.profiles.md):

``` r

gh.profiles()
#>        name vehicle weighting turn.costs default
#> 1       car     car   fastest      FALSE    TRUE
#> 2 car_short     car  shortest      FALSE   FALSE
#> 3      foot    foot   fastest      FALSE   FALSE
gh.profiles(rts_gh)   # profiles of the router that produced rts_gh
#>   name vehicle weighting turn.costs default
#> 1  car     car   fastest      FALSE    TRUE
```

Select a profile per call with `profile =` (the first one is the
default):

``` r

cmp <- rbind(
  car       = as.data.frame(route(m[2, , drop = FALSE], output = "sf"))[, 1:2],
  car_short = as.data.frame(route(m[2, , drop = FALSE], profile = "car_short",
                                  output = "sf"))[, 1:2],
  foot      = as.data.frame(route(m[2, , drop = FALSE], profile = "foot",
                                  output = "sf"))[, 1:2]
)
transform(cmp, minutes = round(time / 60), km = round(dist / 1000, 1))
#>               time     dist minutes  km
#> car        686.361 7919.325      11 7.9
#> car_short  710.252 7858.988      12 7.9
#> foot      6277.071 8718.208     105 8.7
```

### Several routers

[`router()`](../reference/router.md) returns the router object. Use
`make.default = FALSE` to keep the current default and pass a router
explicitly with `route(..., router = )`:

``` r

r_car  <- router(pbf, cache,  make.default = FALSE)
r_multi <- router(pbf, cache2, make.default = FALSE)
route(m, router = r_car)
route(m, router = r_multi, profile = "foot")
```

### Preparing caches ahead of time

With `open = FALSE`, [`router()`](../reference/router.md) builds and
saves the cache without keeping a router in memory. This is useful for
preparing large maps in a separate batch job:

``` r

router("europe-latest.osm.pbf", "gh-cache-europe", open = FALSE)
```

## Tips and troubleshooting

- **Coordinates are latitude first.** Inputs and outputs use `lat, lon`,
  the opposite of the `x, y` (lon, lat) order used by sf and most GIS
  tools.
- **Failed routes.** Points far from the road network (or on unconnected
  islands) produce warnings. In `"matrix"` output those routes have no
  rows, in `"sf"` output they have empty geometries and in `"gh"` output
  `is.na(rts)` flags them.
- **Out of memory.** Increase `java.parameters` (see above) in a fresh R
  session.
- **Changed profiles but nothing happens.** Profiles are baked into the
  cache; use a new cache directory.

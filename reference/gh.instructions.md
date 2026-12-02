# Turn-by-Turn Instructions

Extracts the turn-by-turn instructions of a route as a data frame, one
row per instruction. Instructions are available for `GHPath` objects and
for complete [`GHRoutes`](GHRoutes.md) results.

## Usage

``` r
gh.instructions(x, locale = "en", geometry = c("none", "sf", "list"), ...)

# S3 method for class 'GHPath'
gh.instructions(x, locale = "en",
    geometry = c("none", "sf", "list"), ...)

# S3 method for class 'GHRoutes'
gh.instructions(x, locale = "en",
    geometry = c("none", "sf", "list"), ...)

# S3 method for class 'gh_instructions'
print(x, ..., n = 10L)
```

## Arguments

- x:

  a `GHPath` or `GHRoutes` object as returned by
  `route(..., output = "gh")`.

- locale:

  string, name of the language locale used for the human-readable
  instruction text. See [`gh.translation`](router.md).

- geometry:

  geometry representation to add to the result: `"none"` for no
  geometry, `"sf"` for `sf` line and point columns (requires the sf
  package), or `"list"` for a list-column of latitude/longitude
  matrices.

- n:

  maximum number of rows printed.

- ...:

  parameters passed to methods.

## Details

The instructions are read from the GraphHopper `ResponsePath` Java
object. The returned data frame has one row per instruction with the
columns `step`, `sign`, `direction`, `street`, `text`, `distance`
(metres), `time` (seconds), and `from`/`to` indices.

`from` and `to` are inclusive, 1-based row indices into the point matrix
returned by [`as.matrix()`](https://rdrr.io/r/base/matrix.html) on the
path (columns `lat` and `lon`). The geometry of a step is
`path[from:to, ]`. Consecutive steps share their boundary point, so `to`
of a step is the `from` of the next step. The final step starts at the
last path point; its `sf` line geometry is therefore an empty line
string.

`sign` is the raw GraphHopper sign constant, which is convenient for
filtering. `direction` is a fixed snake-case label derived from it, such
as `"continue"`, `"turn_left"`, `"roundabout"` or `"arrive"`; it is `NA`
for unknown constants. `street` is the street name reported by
GraphHopper and `text` is the localized turn description.

With `geometry = "sf"`, two `sfc` columns are added: `geometry` contains
the `LINESTRING` of each step and `point` contains the maneuver point
(`POINT`) at the beginning of the step. Both use WGS 84 (EPSG:4326).
With `geometry = "list"`, a `points` list-column with latitude/longitude
matrices is added instead.

For a `GHRoutes` object all successful routes are combined and the
columns `route` (input row) and `alt` (alternative index, 1 for the best
route) are prepended. Failed routes are omitted. If the routes were
computed with `alt = TRUE`, every alternative is included.

## Value

A data frame of class `"gh_instructions"` with one row per instruction,
or `NULL` for a path without instructions.

## Note

Instruction extraction is implemented in R on top of the Java bindings.
Each instruction is a Java object, so extracting very large numbers of
routes is slower than plain matrix routing.

## See also

[`router`](router.md), [`GHRoutes`](GHRoutes.md),
[`gh.profiles`](gh.profiles.md)

## Examples

``` r
if (FALSE) { # \dontrun{
## see ?router for how to create a router and routes
rts <- route(m, output = "gh")

## instructions of a single route
gh.instructions(rts[[1]])

## localized descriptions
gh.instructions(rts[[1]], locale = "de")

## all routes at once, with sf geometries
gh.instructions(rts, geometry = "sf")
} # }
```

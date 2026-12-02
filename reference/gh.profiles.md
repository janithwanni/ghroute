# Routing Profiles

Lists the profiles configured for a GraphHopper router.

## Usage

``` r
gh.profiles(router = .default())
```

## Arguments

- router:

  a router object returned by [`router`](router.md), or a
  [`GHRoutes`](GHRoutes.md) object. Defaults to the current default
  router.

## Details

Profiles are fixed when the routing cache is built; changing the
profiles requires a new cache directory (or deleting the old one). The
result lists the profiles configured for the router in the order in
which they were supplied to [`router()`](router.md).

The first profile is marked as `default = TRUE`. It is the profile used
by [`route()`](router.md) when `profile` is omitted.

Calling `gh.profiles()` on a router created with `open = FALSE` works as
well, even though such a router cannot compute routes in the current
session.

## Value

A data frame with one row per profile and the columns `name`, `vehicle`,
`weighting`, `turn.costs` and `default` (logical, `TRUE` for the first
profile). A router without profiles yields a zero-row data frame with
the same columns.

## See also

[`router`](router.md), [`gh.profile`](router.md),
[`gh.instructions`](gh.instructions.md)

## Examples

``` r
if (FALSE) { # \dontrun{
## see ?router for how to create a router
gh.profiles()

## profiles of a specific router or a routing result
gh.profiles(router_obj)
gh.profiles(rts)
} # }
```

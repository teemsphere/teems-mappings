# GTAP-AEZ set mappings

Aggregations of the 18 agro-ecological zones, for the `AEZS` set and for
the `ENDW` set that contains them. Generated from the database's own
element lists by
`teems_dev/scripts/gtap_aez_scoping/make_aez_mappings.R`; regenerate
rather than editing by hand.

## The zones

The 18 AEZs are six **lengths of growing period** (LGP — the FAO/IIASA
term for the days per year when temperature and moisture permit crop
growth, in 60-day intervals) crossed with three **climatic zones**, so
`AEZ k = (zone - 1) * 6 + lgp`:

| | LGP1 | LGP2 | LGP3 | LGP4 | LGP5 | LGP6 |
|---|---|---|---|---|---|---|
| | 1-60 d | 61-120 d | 121-180 d | 181-240 d | 241-300 d | > 300 d |
| tropical | AEZ1 | AEZ2 | AEZ3 | AEZ4 | AEZ5 | AEZ6 |
| temperate | AEZ7 | AEZ8 | AEZ9 | AEZ10 | AEZ11 | AEZ12 |
| boreal | AEZ13 | AEZ14 | AEZ15 | AEZ16 | AEZ17 | AEZ18 |

The zone ordering is confirmed against the v12a land-cover data (`LCOV`):
Brazil, Indonesia and Colombia hold 92 / 96 / 82 % of their land in
AEZ1-6; the USA 88 % in AEZ7-12; Russia, Canada, Finland and Sweden
63 / 67 / 66 / 63 % in AEZ13-18.

Note that LGP is not a pure season-length measure — it "depends on
temperature, precipitation, soil characteristics and topography"
(Hertel, Lee, Rose and Sohngen, GTAP Working Paper No. 44, footnote 4),
so it already embeds the thermal regime that the climatic zone reports
on its own.

## The mappings

| name | AEZS | ENDW | description |
|---|---|---|---|
| `full` | 18 | 25 | identity |
| `lgp` | 6 | 13 | the six growing-period bins, pooling climatic zones |
| `climate` | 3 | 10 | the three climatic zones, pooling growing periods |

`lgp` is the aggregation the source literature uses: Hertel et al.
footnote 7 aggregates "land rents from AEZs 1, 7, and 13, which have the
same 1-60 day growing period", and reports its results on six aggregated
AEZs. It is also the better-balanced cut — LGP pools to 31 / 18 / 16 /
13 / 10 / 11 % of world land, against 36 / 53 / 11 % for the climatic
zones.

Land is heavily concentrated away from the long-season boreal corner:
**AEZ17 is 0.009 % of world land and AEZ18 is 0.000 %** (boreal land
rarely supports a 240-day season). A `full` run therefore carries two
essentially empty land endowments into the CET land-supply nest; `lgp`
and `climate` both absorb them.

Aggregating AEZs costs less than it might appear on the land-*demand*
side: the AEZ substitution elasticity is deliberately high (20), because
land rents for a homogeneous commodity must move together across zones.
What coarsening loses is heterogeneity in the CET land-*supply*
structure.

## Non-AEZ endowments

Every `ENDW` mapping leaves labour, capital and natural resources at
**identity**; only the AEZ elements are aggregated, so the mapping name
describes the AEZ axis alone. A run that also wants labour pooled needs
its own mapping — `ENDW` takes a single mapping covering all
endowments, so the two axes cannot be composed.

This differs from the ad-hoc CSVs used during the GTAP-AEZ program,
which pooled the five labour types into `labor`. With those, the model
returns qgdp chn 5.230730 / row 4.039259 / usa 3.489276 on the
`big3 x macro_sector` band; with `full` here it returns 5.230618 /
4.036321. Both are correct — they are different aggregations, not a
change in the model.

## Element case

Source elements are lowercase, matching the shipped internal mappings
(`GTAPv12/GTAPv7/ENDW/full.csv`). Passing one of these as a *user*
mapping (`ENDW = "<path>.csv"`) instead compares case-sensitively
against the raw HAR spellings — `AEZ1`, `Capital`, `NatlRes` — before
lowercasing, so it would fail the coverage check. Capitalised copies for
that path are written to
`teems_dev/scripts/gtap_aez_scoping/mappings/`.

## Loading

These files are **not yet loaded as internal mappings.** The data-raw
scan walks `<db version>/<data format>/<set>/`, i.e. `GTAPv12/GTAPv7/…`,
so a directory at the layer position is not traversed and the shipped
tables are untouched (verified: every merged table is content-identical
and NA-free with these files present). Making them selectable as
`AEZS = "lgp"` needs the mapping tree keyed by model layer, since the
AEZ `ENDW` has 25 elements against the standard 8 and the two cannot
share one merged table.

**References:** Hertel, T.W., H.-L. Lee, S. Rose and B. Sohngen,
"Modeling Land-use Related Greenhouse Gas Sources and Sinks and their
Mitigation Potential", GTAP Working Paper No. 44, 2008.

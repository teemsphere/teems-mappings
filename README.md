# teems-mappings

Set aggregation mappings for use with the [`teems`](https://github.com/teemsphere/teems-R) R package. Each mapping is a two-column CSV file that maps disaggregated (origin) set elements to their aggregated counterparts and can be passed directly to [`ems_data()`](https://teemsphere.github.io/data_load.html) by name.

## Repository structure

Mappings are organized by GTAP database version and data format:

```
teems-mappings/
├── GTAPv9/
│   ├── GTAPv6/        # Classic GTAP v6.2 format (TRAD_COMM, ENDW_COMM, REG, CGDS_COMM)
│   └── GTAPv7/        # Standard GTAP v7.0 format (COMM, ACTS, ENDW, REG)
├── GTAPv10/
│   ├── GTAPv6/
│   └── GTAPv7/
├── GTAPv11/
│   ├── GTAPv6/
│   ├── GTAPv7/
│   ├── GTAP-AEZ/      # GTAP-AEZ layer: AEZS, ENDW (the AEZ land endowments)
│   ├── GTAP-CM/       # GTAP-CM layer: ACTS (the critical minerals sector splits)
│   └── GTAP-EP/       # GTAP-Power layer: ACTS (the electricity technologies)
└── GTAPv12/
    ├── GTAPv6/
    ├── GTAPv7/
    ├── GTAP-AEZ/
    └── GTAP-EP/
```

A model layer that redefines a set's elements (GTAP-AEZ replaces the endowments with the agro-ecological zones, GTAP-Power replaces the electricity activity with transmission and the generation technologies) carries its own mappings for that set alongside the data-format ones; `ems_data()` reads the layer's bucket first and falls back to the data format for every other set. GTAP-E leaves every element list alone and reads the `GTAPv7` mappings unchanged.

## File format

Each mapping is a two-column CSV where the first column contains origin (disaggregated) set elements and the second column (`mapping`) contains destination (aggregated) elements:

```
REG,mapping
chn,asia
usa,oecd
deu,oecd
...
```

Element names are lowercase in both columns. `teems` folds every set element to lowercase on input (the database's own `Land`, `NatlRes` or `CGDS` included), so a custom mapping may use any case, but the mappings kept here are lowercase throughout.

## Available mappings

### Region (`REG`)

Available for all database versions and both data formats.

| Name | Elements | Description |
|------|----------|-------------|
| `big3` | chn, usa, row | China, United States, Rest of World |
| `AR5` | asia, eit, lam, maf, oecd | IPCC Fifth Assessment Report regions |
| `WB7` | 7 regions | World Bank 7-region classification |
| `WB23` | 23 regions | World Bank 23-region classification |
| `R32` | 32 regions | IIASA [SSP mapping](https://tntcat.iiasa.ac.at/SspDb/dsd?Action=htmlpage&page=10) |
| `large` | ~15 regions | Broad regional groupings |
| `huge` | ~30 regions | Intermediate regional groupings |
| `full` | All | No aggregation |

The `AR5`, `WB7`, and `WB23` mappings are derived from the [countrycode](https://vincentarelbundock.github.io/countrycode/#/man/codelist) R package (`ar5`, `region`, and `region23` respectively).

### Sector (`TRAD_COMM`, `COMM`, `ACTS`)

| Name | Elements | Description |
|------|----------|-------------|
| `macro_sector` | crops, food, livestock, mnfcs, svces | Broad five-sector aggregation |
| `food` | ~15 sectors | Detailed food and agricultural breakdown |
| `energy` | ~20 sectors | Detailed energy sector breakdown |
| `eite` | 16 sectors | Energy-intensive, trade-exposed industries (chemicals, non-metallic minerals, steel, non-ferrous metals, paper) apart from the fuels, electricity and transport, over a macro remainder |
| `energy_nest` | 9 sectors | Coal, gas (with gas distribution), oil (with petroleum products) and electricity kept apart over a macro remainder; the coarsest aggregation the GTAP-E energy nest admits |
| `manufacturing` | ~15 sectors | Detailed manufacturing breakdown |
| `services` | ~10 sectors | Detailed services breakdown |
| `medium` | ~30 sectors | Intermediate aggregation |
| `full` | All | No aggregation |

### Endowments (`ENDW_COMM`, `ENDW`)

| Name | Elements | Description |
|------|----------|-------------|
| `labor_agg` | capital, labor, land, natlres | Aggregated labor endowments |
| `labor_diff` | capital, land, natlres, sklab, unsklab | Skilled labor (officials and managers, technicians) apart from unskilled labor (clerks, service and shop workers, agricultural and other workers), the grouping of Walmsley and Carrico (2013) |
| `full` | All | No aggregation |

### GTAP-AEZ layer (`AEZS`, `ENDW`)

GTAP 11 and 12 AEZ databases. The `ENDW` mappings carry the 18 AEZ land endowments through the same grouping as `AEZS`, with the other endowments unchanged.

| Name | Elements | Description |
|------|----------|-------------|
| `climate` | boreal, temperate, tropical | Climate zones |
| `lgp` | lgp1 to lgp6 | Length-of-growing-period bands |
| `full` | All | No aggregation |

### GTAP-Power layer (`ACTS`)

GTAP 11 and 12 Power databases (76 activities). The standard sector mappings cannot be applied to a GTAP-Power database: every one of them sends the electricity activities to a single bucket, merging base-load with peak-load generation so that the model's `EBL` and `EPL` nests overlap.

| Name | Elements | Description |
|------|----------|-------------|
| `power` | 11 sectors | The official GTAP-Power reference aggregation: transmission, base load and peak load apart over coal, oil, gas, petroleum products and a macro remainder |
| `power_tech` | 22 sectors | Every generation technology kept apart over the `energy_nest` fuels and a macro remainder |
| `eite` | 18 sectors | The `eite` industries with transmission, base load and peak load apart |
| `full` | All | No aggregation |

### GTAP-CM layer (`ACTS`)

The GTAP 11c critical minerals database (134 activities): GTAP-Power with the circular economy and critical minerals sector splits. It is read through the GTAP-Power layer, so every mapping keeps base-load and peak-load generation apart. Generated by `teems-dev/scripts/set_mappings/make_eite_cm_mappings.R`; regenerate rather than editing by hand.

| Name | Elements | Description |
|------|----------|-------------|
| `cm` | 65 sectors | The aggregation template shipped with the database: every critical minerals sector and generation technology apart over the GTAP-Power remainder |
| `cm_chain` | 19 sectors | The supply chain by stage: minerals, refined minerals, batteries, magnets, nacelles, solar panels, electric and combustion vehicles |
| `battery` | 31 sectors | The battery chain element by element: lithium, graphite, manganese, nickel and cobalt (mined and refined), the five battery chemistries, the vehicle types and parts |
| `wind_solar` | 29 sectors | Rare earths, magnets and nacelles; silver and solar panels; every generation technology apart |
| `power`, `power_tech`, `eite` | 11, 22, 18 sectors | The GTAP-Power mappings of the same name, with each split sector following its parent |
| `full` | All | No aggregation |

## Usage

Internal mappings are referenced by name (without the `.csv` extension) in `ems_data()`. The set argument name must match the set as declared in the model file.

## External (custom) mappings

Custom mappings can be supplied as a path to a two-column CSV file, data frame, or data frame extension (e.g., tibble, data table) in the same format as the files in this repository. Column names are irrelevant -- first column will be read as the original element while the mapping is taken from the second column. The file path (or data frame object) is passed in place of the mapping name:

as a CSV file:

```r
data <- ems_data(
  dat_input = "path/to/gsdfdat.har",
  par_input = "path/to/gsdfpar.har",
  set_input = "path/to/gsdfset.har",
  REG       = "path/to/custom_REG_mapping.csv",
  COMM      = "macro_sector",
  ACTS      = "macro_sector",
  ENDW      = "labor_agg"
)
```

or where df_REG is a data frame:

```r
data <- ems_data(
  dat_input = "path/to/gsdfdat.har",
  par_input = "path/to/gsdfpar.har",
  set_input = "path/to/gsdfset.har",
  REG       = df_REG,
  COMM      = "macro_sector",
  ACTS      = "macro_sector",
  ENDW      = "labor_agg"
)
```

## Related repositories

- [`teems-R`](https://github.com/teemsphere/teems-R) — R package
- [`teems-models`](https://github.com/teemsphere/teems-models) — Vetted models
- [Documentation](https://teemsphere.github.io/) — Full manual

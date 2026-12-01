# CW3E product naming and organization

Apply this guide when generating static images or data products for publication on the CW3E website. It summarizes the [Operational Product Organization Standardization document](https://docs.google.com/document/d/1v0SUc8s-poK465xwsoEH1uv3V8PuLSw89at-ZmAbbaM/edit?tab=t.0#heading=h.jm3gklqnsjzn), reviewed December 1, 2026.

The source document and current administrator instructions take precedence over this summary. Coordinate new products and delivery from AWARE and/or merced with **cw3e-help-g@ucsd.edu** or the **cw3e-help** Slack channel early. See [website development guidance](CW3E_WEBSITE_GUIDANCE.md) for WordPress integration and accessibility.

## Directory and filename pattern

The source specifies this publication destination pattern:

```text
/data/projects/website/mirror/htdocs/{images,products}/<Product>/<Software_Version>/<Source>/<Domain>/<TimeStamp>/<RunVersion>/<Product>__<Software_Version>__<Source>__<Domain>__<TimeStamp>__<RunVersion>[__<TimeStep>].<Format>
```

Choose either `images` or `products`; do not use the braces literally. Square brackets mark an optional filename suffix. Filename fields are separated by **double underscores**. Single underscores may occur within identifiers.

This is the publication layout, not an assertion that the same path is mounted on AWARE or merced. Have the support team confirm source output locations and transfer arrangements.

| Field | Meaning and rules from the source |
| --- | --- |
| `images` | Visual outputs such as PNG and JPEG. |
| `products` | Data outputs such as NetCDF and CSV. Coordinate placement of interactive-page JSON with the support team. |
| `Product` | Unique, first-come-first-served identifier in lowercase snake_case; replace spaces with underscores. |
| `Software_Version` | Integer starting at `1`; increment for algorithmic or visualization changes. |
| `Source` | Established model or data-source identifier. Examples include `GEFS`, `WWRF_9km_ECMWF`, and `WWRF_ml`. Add new entries to the CW3E Wiki reference table. |
| `Domain` | Established spatial domain or location. Examples include `conus`, `wwrf_d01`, `global`, `38N111W`, `CNRFC_ASCC`, and `CW3E_BBY`. Add new domains to the Wiki reference table. |
| `TimeStamp` | Product datetime in UTC, using `YYYYMM[DD[HH[MM]]]`: year/month with optional day, hour, and minute as appropriate. Confirm what the timestamp represents for the product, including forecast initialization versus valid time. |
| `RunVersion` | Integer starting at `1`; increment when a dataset is regenerated or corrected. It remains a required field even when the optional timestep is absent. |
| `TimeStep` | Optional incrementing step with a programmatically documented meaning. The source strongly prefers `Fxxx`, allowing the number of digits and step interval to vary as needed. Do not assume every step is one forecast hour. |
| `Format` | Output file extension corresponding to the actual format. |

Preserve registered source and domain identifiers, including case. The lowercase snake_case rule is explicitly for `Product`; do not automatically lowercase every field.

Keep repeated directory and filename fields consistent. Software version and run version describe different changes and must not be combined.

## Illustrative examples using the formal pattern

These examples apply the formal template; they are not copied from the source's inconsistent sample tree. Identifiers and timestep meaning must still be confirmed for a real product.

| Case | Relative path under `htdocs` |
| --- | --- |
| Image with a timestep | `images/precip_forecast/1/wwrf_gfs/conus/2025102000/1/precip_forecast__1__wwrf_gfs__conus__2025102000__1__F000.png` |
| Corrected run of that image | `images/precip_forecast/1/wwrf_gfs/conus/2025102000/2/precip_forecast__1__wwrf_gfs__conus__2025102000__2__F000.png` |
| Data file without a timestep | `products/precip_forecast/1/wwrf_gfs/conus/2025102000/1/precip_forecast__1__wwrf_gfs__conus__2025102000__1.nc` |

The source also illustrates steps `F000, F001, …, F168`; four-digit steps in increments of 90; and steps incrementing by 3 through 168, then by 6 through 204. Document the actual mapping and zero-padding for the product.

## Metadata and configuration

The source provides two metadata templates and separately requires a JSON configuration in **each Domain directory**.

| Location | Purpose and contents |
| --- | --- |
| `<Product>/product_config.json` | Product name, description, contact, product metadata, available software versions, and current version. |
| `<Product>/<Software_Version>/version_config.json` | Software version, description of changes, first/last product dates, and version metadata. |
| `<Product>/<Software_Version>/<Source>/<Domain>/` | JSON configuration covering visualization settings (color maps, ranges, units), descriptions and relationships, version lineage, first available date, active status, and freshness/availability monitoring hooks. The source does not specify this file's name or full schema; confirm them with the support team. |

Product-level example adapted from the source, with its trailing comma removed so this is valid JSON. Replace illustrative values and the contact with the actual product details.

```json
{
  "name": "precip_forecast",
  "description": "24-hour accumulated precipitation forecast from WWRF models.",
  "contact": "<product-owner-contact>",
  "product_metadata": {
    "category": "forecast",
    "data_type": "gridded",
    "spatial_resolution_km": 3,
    "temporal_resolution_hr": 6
  },
  "versions": [1, 2],
  "current_version": 2
}
```

Software-version example from the source:

```json
{
  "software_version": 2,
  "software_description": "Updated WWRF visualization using improved color maps and new thresholds.",
  "first_product_date": "2025-09-01",
  "last_product_date": "",
  "version_metadata": []
}
```

These examples do not define a complete validation schema. Do not invent required keys for the unspecified domain configuration.

## Source discrepancies to resolve before implementation

- The source's sample tree has a `2025102000` timestamp directory but `20251020` in filenames, and omits the separate required `RunVersion` filename field. Use the formal template when drafting new output names, and confirm any legacy exceptions with the support team before implementing or renaming existing products.
- The timestep is described as an integer but illustrated with an `F` prefix. Treat `Fxxx` as its filename representation and document the numeric meaning. One four-digit sequence starts with `F0090` while its explanation says `F090`; confirm the intended padding.
- The per-domain JSON requirement has no accompanying filename or full template. Do not substitute the product-level or software-version configuration for it.
- The CW3E Wiki source/domain reference tables are mentioned without links. Obtain the current tables or confirmation from the team before registering new identifiers.

Do not silently rewrite established products to resolve these discrepancies. Flag the specific question and coordinate the intended convention with the support team.

# Developing products for the CW3E website

Use this guide when designing, generating, reviewing, or modifying products intended for the CW3E public website, including static forecast images and interactive pages embedded in WordPress.

## Coordinate early

Ask the project owner to contact **cw3e-help-g@ucsd.edu** or the **cw3e-help** Slack channel as early as possible, ideally before choosing an architecture or building a substantial prototype. Early coordination helps avoid rework for hosting, security, accessibility, data delivery, and WordPress integration. The agent should identify what needs to be discussed; do not send a message on the user's behalf unless asked.

Share the product's purpose, intended audience, proposed interactions, source system (AWARE, merced, or both), example output or a small prototype, data volume and update frequency, external dependencies, and expected maintainer. Confirm the publication approach and destination with the support team.

Do not invent CW3E naming rules, filesystem paths, public URLs, transfer mechanisms, or WordPress permissions. If an unresolved detail would change the implementation, ask a focused question. Otherwise keep it configurable and continue with the independent work.

## Choose the simplest publication approach

### Products that fit the existing static-image model

Use the existing CW3E image publication workflow when it meets the product's needs.

- Follow [CW3E product naming and organization](CW3E_PRODUCT_NAMING_STANDARD.md), based on the linked operational standard. Use the prescribed directory layout, filename fields, versions, and metadata. Confirm unresolved details with the support team; do not create a competing convention.
- Coordinate delivery from **AWARE and/or merced**, covering both systems when the workflow uses both. The support team will arrange or confirm how generated products reach the correct website location.
- Confirm required product identifiers, model/cycle and valid-time conventions, update cadence, and retention before finalizing output names.
- Provide appropriate image descriptions and any longer explanation needed to communicate the scientific information accessibly.

### Interactive pages

Prefer a static frontend with all interactions running in the browser and data prepared ahead of time. An interactive page does not, by itself, require an application server.

Deliver:

- A body HTML fragment suitable for insertion into a new CW3E WordPress page, without document-level `html`, `head`, or `body` tags.
- **One CSS file and one JavaScript file** for the deployed page. Bundle dependencies into these where practical. Any additional required assets or files must be documented and discussed with the support team.
- Data files, preferably JSON, served from an agreed public folder, with separate files for different dates or cycles as appropriate.
- A small standalone preview page may wrap the same fragment for local development; keep the WordPress fragment clearly identified.

The deployed result should run as static files without a development server, runtime package installation, server-side rendering, or a new backend service. Build tools may be used during development if needed; include reproducible build instructions and the deployable output. If the requirements cannot fit this approach, explain why and discuss alternatives with cw3e-help-g@ucsd.edu or the cw3e-help Slack channel before committing to another architecture.

## Make WordPress integration straightforward

- Start with simple, minimal CSS that allows the WordPress theme to supply typography and page layout. Refine appearance after embedding.
- Put the product inside a uniquely named wrapper. Scope CSS selectors and JavaScript DOM queries to that wrapper; avoid global resets, generic IDs, and changes to the site's navigation or theme.
- Keep behavior in the JavaScript file rather than inline event handlers. Avoid unnecessary global variables and reliance on a particular WordPress plugin or theme.
- Keep asset and data base URLs easy to configure. Resolve data requests against the agreed public base URL rather than assuming the WordPress page URL matches the data directory.
- Coordinate stylesheet/script loading with the web team. Do not assume WordPress will preserve script tags pasted into page content or that the author can change site settings.
- Verify the embedded page in WordPress as well as the standalone preview, including theme styles, keyboard focus, script loading, and responsive layout.

## Host dependencies locally and disclose external requests

Download and host required third-party JavaScript and CSS with the product instead of loading them from public CDNs at runtime. Include their required fonts, icons, images, workers, or other assets, and check for nested remote requests.

Pin dependency versions, preserve licenses and attribution, and document their sources and update process. Prefer native browser features and a small dependency set.

Identify any remaining runtime external services, including map tiles, geocoding, analytics, or APIs, and discuss them with the support team early. Hosting a map library locally does not remove its tile-service dependency. Confirm service terms, attribution, availability, and any browser-visible key restrictions before use.

## Publish data for browser use

- Prefer compact JSON containing only the public data needed by the page. Agree on a stable schema, dated file layout, available-date discovery (such as a small manifest), and retention.
- Include units, source/model, forecast initialization and valid times where relevant, and an explicit time zone. Distinguish missing values from zero.
- Load only the selected date/cycle or other necessary subset; avoid downloading the entire archive on page load.
- Coordinate HTTPS hosting, content types, caching, and CORS with the support team. A publicly reachable folder may still need CORS configuration when its origin differs from the page.
- Publish complete data files before making them available in the date list or manifest. Agree on a cache/version strategy so updates do not combine incompatible code and data.
- Show loading, unavailable-data, and error states. Display the selected date/cycle and data freshness clearly; never silently substitute an older product as current.
- Treat everything delivered to the browser as public, including JSON, source code, and configuration. Keep credentials, private data, and privileged API calls out of the frontend. Render data as text or through safe DOM operations rather than inserting untrusted HTML.

## Build accessibility in from the beginning

Target **WCAG 2.1 Level AA**, including applicable Level A criteria, to support the DOJ Title II web accessibility requirements. Apply accessibility to static images and interactive pages. This short checklist is a starting point, not a complete conformance assessment.

- Use semantic headings, native controls, descriptive labels, and meaningful link text.
- Make every interaction keyboard accessible, with logical focus order, visible focus, and no keyboard traps. Check map layer checkboxes, sliders, date pickers, and playback controls explicitly.
- Provide text alternatives for images and meaningful text summaries or tables for charts and maps. A short alt attribute alone may not explain a complex scientific graphic.
- Do not convey meaning through color alone. Meet applicable text and control contrast requirements.
- Support zoom, narrow screens, and reflow. Provide alternatives to pointer gestures or hover-only information.
- Expose control names, values, states, and relevant loading/error updates to assistive technology. Provide pause controls for automatic playback; avoid flashing content.
- Provide required captions and other alternatives when including audio or video.

Use automated accessibility checks plus manual keyboard, zoom/reflow, and screen-reader checks on representative interactions. Repeat relevant checks in the final WordPress page. Record what was tested, any unresolved barriers, and what still needs review. Do not claim compliance solely because an automated scan passes.

## Handoff

Provide the HTML fragment, CSS, JavaScript, required local assets and licenses, sample JSON and schema, and a short README covering:

- How to build or regenerate the deliverable, configure URLs, and embed/load it in WordPress.
- Data production and delivery from AWARE and/or merced, update cadence, dated files, caching, retention, and missing/stale-data behavior.
- Dependencies and remaining external requests.
- Functional and accessibility checks, known limitations, and the person responsible for ongoing code and data maintenance.

Arrange review with cw3e-help-g@ucsd.edu or the cw3e-help Slack channel before public release.

## References

- [CW3E product naming and organization](CW3E_PRODUCT_NAMING_STANDARD.md)

Local publication requirements above were supplied by the CW3E site administrator on December 1, 2026. Current administrator instructions take precedence.

- [DOJ overview of the Title II web accessibility rule](https://www.ada.gov/resources/2024-03-08-web-rule/)
- [WCAG 2.1 Recommendation incorporated by the DOJ rule](https://www.w3.org/TR/2018/REC-WCAG21-20180605/)
- [W3C WAI: Easy Checks — a first accessibility review](https://www.w3.org/WAI/test-evaluate/preliminary/)

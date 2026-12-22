---
tags: news, cyberia, cyberia-my
date: 2026-12-21
---
# the globe reads Indonesia's kecamatan and desa from HDX

cyberia-my #46 restored two levels of divisions on the globe. geoBoundaries no longer serves gbHumanitarian: on 2026-12-09 `api/current/gbHumanitarian/IDN/ADM3/` and `ADM4/` answer 404, and `releaseData/gbHumanitarian` is gone from wmgeolab/geoBoundaries. rebuilding the divisions after the loss of front-primary's volume therefore lost Indonesia's kecamatan and desa.

the same data, OCHA's common operational dataset (`cod-ab-idn`, CC BY-IGO), is now read straight from HDX. the GeoJSON archive is fetched by the package API, the level is re-written as `shapeName` features in the cache, and its licence goes to `sources.json`.

the same day cyberia-my #47 corrected the deploy notes: the README and the docstrings of two scripts named `cyberproxy`, the host retired on 2026-10-27, and now name `front-primary`. no behaviour changed.

## sources

- https://github.com/cyberia-to/cyberia-my/pull/46
- https://github.com/cyberia-to/cyberia-my/pull/47

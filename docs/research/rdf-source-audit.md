# RDF library source audit

2026-12-16 — alternatives only; no architecture selected.

## Measured GitHub mirror trees
Counts include .c/.h/.hpp under src and include, excluding tests, docs and dependencies; include tools and platform variants. Tree hashes are not commit hashes.

| Project | Meson version on main | Tree | Files | Bytes |
|---|---|---|---:|---:|
| Serd | 0.32.11 | 3c7e7b1c1376083c4236e95f13e4f495dfb2e5cc | 29 | 213995 |
| Sord | 0.16.22 | 4b5232bb91e7f2f1b84df384494d073fabbcd312 | 8 | 109232 |
| Zix | 0.8.3 | 3a026cd65b26eba0c8c60c7f8fdaa9acd97ba4b6 | 49 | 224345 |

Sources: https://github.com/drobilla/serd ; https://github.com/drobilla/sord ; https://github.com/drobilla/zix ; respective main meson.build. Serd serdi.c 10584 bytes; Sord sord.c 37134, syntax.c 5391, public C header 15887, validator 24025, CLI 6067, C++ wrapper 18261. Zix includes B-tree, hash, allocator, ring, filesystem and platform-specific threading/semaphore implementations. No isolated closure or binary measured.

## Dependency correction
Sord meson.build links core against math, zix-0 >=0.4.0 and serd-0 >=0.30.10. PCRE2 is optional and attached to sord_validate, not core. Zix build has configurable threads dependency. Serd 0.x README states no external dependency beyond C standard library; platform requirements still need checking. Primary licenses ISC for Serd/Sord; per-file license audit pending.

## Additional version alternative
Serd 1.0.1 documentation https://drobilla.net/files/serd_sphinx_docs/singlehtml/ describes SerdModel, indexed statements and streaming I/O, with configurable SPO/SOP/OPS/OSP/PSO/POS indices. C++ wrapper docs https://drobilla.net/files/serdpp_docs/. This is a distinct API generation from the measured GitHub main 0.32.11; source, release status and dependency closure of 1.x not verified. Do not assume compatibility with Sord or identical footprint. Serd 0.x API https://drobilla.net/docs/serd/. Package references https://formulae.brew.sh/formula/sord and https://formulae.brew.sh/formula/serd.

## Evaluation options
Compare native typed records, SQLite recursive queries, Serd 0.x interchange, Serd+Sord graph, Serd 1.x graph, and hybrid approaches without ranking. RDF triples can represent location, capability, controller and served space. Indexed pattern matching is not full SPARQL, OWL reasoning, JSON-LD processing or transactional persistence. Evaluate cycle-safe hierarchy traversal, multi-hop queries, import/export, namespace handling, memory per statement, index tradeoffs, updates, recovery, malformed inputs and AROS runtime compatibility. No build or port attempted. No Matter Express changes.

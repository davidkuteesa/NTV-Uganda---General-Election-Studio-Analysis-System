# System Architecture

## High-Level Flow
1. **Ingestion Layer:** Receives structured tally updates from constituency feeds and operator dashboards.
2. **Validation & Deduplication:** Verifies incoming records against expected constituency mappings before writing to MySQL.
3. **API & Caching Layer:** Lightweight PHP/JSON endpoints serve aggregated totals with short-TTL caching to handle peak election-night traffic.
4. **Broadcast Display Layer:** High-contrast, AJAX-driven frontend dashboards optimized for studio monitors and on-air graphics.

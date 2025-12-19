# Database Schema (Sanitized Overview)

Core tables used for multi-cycle historical comparisons and live tallying:

| Table | Purpose | Key Fields |
|---|---|---|
| `elections` | Cycle metadata (e.g., 2006–2026) | `id`, `year`, `election_type`, `status` |
| `constituencies` | Master regional & district registry | `id`, `region`, `district`, `constituency_name` |
| `candidates` | Candidate profiles and party affiliations | `id`, `full_name`, `party_code`, `election_id` |
| `results_live` | Validated tally records | `id`, `constituency_id`, `candidate_id`, `votes`, `updated_at` |
| `audit_logs` | Change tracking for studio verification | `id`, `operator_id`, `action`, `created_at` |

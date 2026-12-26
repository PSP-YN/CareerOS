# Risk Register — CareerOS

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| COS-R01 | Guest workspace from one user merges into another account | High | Account-bound local cache, explicit import and per-user partitioning. |
| COS-R02 | Concurrent devices overwrite full workspace | High | Revision/CAS or normalized records with conflict resolution. |
| COS-R03 | LocalStorage exposes resume/interview personal data | Medium/High | Shared-device warning, optional encryption and clear controls. |
| COS-R04 | Hosted AI receives identifiable/confidential free text | High | User review, data minimisation and clear provider disclosure. |
| COS-R05 | AI advice invents or biases career guidance | Medium/High | Structured evaluation, caveats and source/evidence separation. |
| COS-R06 | Readiness/interview heuristic mistaken for hiring probability | High | Persistent adjacent disclaimers; avoid predictive claims. |
| COS-R07 | Stale provider/model ID breaks coaching or increases cost | Medium | Model allowlist, availability checks and provider registry. |
| COS-R08 | Age self-attestation mistaken for verified age assurance | Medium | Accurate wording and legal review. |
| COS-R09 | Draft privacy/terms omit legal operator details | High pre-launch | Complete and review notices before broad public launch. |
| COS-R10 | Admin question bank access misconfigured | High | Maintain server-side app_metadata role check and RLS regression. |
| COS-R11 | No payer or retention in crowded career-tools market | High | Paid cohort and institutional pilot validation. |
| COS-R12 | Account deletion leaves local browser copy | Medium | Explicitly explain and provide local clear option. |

Ratings are preliminary; no penetration test or live acceptance was conducted.
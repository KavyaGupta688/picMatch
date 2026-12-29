# Metrics (measured results only)

Fill each row from a real test run. Leave blank until measured. Never copy numbers from examples.
For every row record: the date, the commit SHA, the test method, and the dataset or load size.

| Metric | Method | Result | Date | Commit |
|---|---|---|---|---|
| Face search precision | Labeled test set, threshold = ___ | | | |
| Face search recall | Same set and threshold | | | |
| Photos processed per minute, 1 worker | Upload N photos, measure time to `ready` | | | |
| Photos processed per minute, 2 workers | Same | | | |
| Photos processed per minute, 4 workers | Same | | | |
| Search p95 latency at 10k faces | k6 against `/g/session/search` | | | |
| Search p95 latency at 50k faces | Same | | | |
| Search p95 latency at 100k faces | Same | | | |
| Gallery endpoint p95, before cache | k6 | | | |
| Gallery endpoint p95, after cache | k6 | | | |
| Thumbnail size reduction vs original | Average over N photos | | | |
| Cache hit ratio | Redis stats during load test | | | |
| Resumable upload success after simulated drops | Network throttle test | | | |
| Small-tenant time-to-ready during large bulk upload | Two-tenant test | | | |
| Outbox crash test: photos lost | Kill worker after upload completion | | | |
| Circuit breaker test: p95 of unrelated endpoints with face service down | k6 | | | |
| RBAC matrix size (role x route combinations) | Count from test output | | | |
| Cross-tenant access attempts denied | Count from isolation suite | | | |
| Curation agreement with manual picks | Sample gallery, N photos | | | |
| Group search p95 on 50,000-photo event | k6 | | | |
| Estimated cost per 1,000 photos | Compute and storage estimate, state assumptions | | | |

## Notes on honesty
- Say how synthetic data was produced (for example duplicated or transformed consented images, or synthetic embeddings).
- State the hardware and instance sizes used.
- Report failures and limits too (for example accuracy drop with side angles or low light).

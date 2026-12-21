# RSS Digest Demo

Simple notes on parsing Atom/RSS XML feeds into clean daily digests.

## Design Notes
- Feed polling intervals and conditional ETag headers
- Deduplicating entries by GUID and canonical timestamp
- Generating lightweight static HTML summaries without client bloat

## Caching & Reliability

- Honor If-Modified-Since and ETag responses to cut redundant bandwidth
- Apply exponential backoff when upstream feeds return 429 or 5xx
- Normalize ISO-8601 publication dates to UTC before sorting digests

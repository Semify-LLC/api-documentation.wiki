# Reports & Data Retrieval

Common endpoints
- Export campaign performance: GET /api/v2/reports/campaigns/{campaign_id}
- Aggregate reports across campaigns: GET /api/v2/reports?from=YYYY-MM-DD&to=YYYY-MM-DD

Pagination & format
- Many endpoints support CSV or JSON output. Use query param `format=csv` when available.
- Use pagination controls and store last retrieved `offset`/`page` to resume.

Tips
- Schedule regular pulls (daily/hourly) depending on SLA.
- Use incremental pulls (by updated_at) to minimize payloads.
# Task

An Apache-style access log is available at `/app/access.log`.

Generate `/app/report.json` with exactly this structure:

```json
{
  "total_requests": <integer>,
  "unique_ips": <integer>,
  "top_path": "<string>"
}
```

Definitions

1. total_requests = total number of log entries.
2. unique_ips = number of unique client IP addresses.
3. top_path = the request path appearing most often.

Success Criteria

1. `/app/report.json` exists.
2. It is valid JSON.
3. It contains exactly the required fields.
4. All values are correct.
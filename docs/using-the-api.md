# Using the API

This page describes patterns that repeat across the Communal Platform API. Always confirm details for a specific path in the **API Reference**, including exact query parameter names and response schemas.

## Base URL and JSON

- Requests use **HTTPS** against your environment’s base URL (production: `https://api.getcommunal.com/api`).
- Unless noted otherwise, send and expect **JSON** with `Content-Type: application/json` where a body is required.
- Authenticate with **Bearer** tokens as described in [Authentication](./authentication.md).

## Pagination

**List endpoints are paged by default.** Unless you ask for something else, a list returns the first **30** records. If you only read the first response, the list can look incomplete: records you just added won't appear if they fall after the first 30. Read the paging fields in every list response and keep requesting pages until you reach the last one.

### Request parameters

| Parameter | Default | What it does |
|-----------|---------|--------------|
| `page[number]` | `1` | The page to return, starting at 1. |
| `page[size]` | `30` | How many records to return per page, up to 500. |

The square brackets are part of the parameter name: `?page[number]=2&page[size]=100`. If your HTTP client rejects brackets in a query string, encode them: `?page%5Bnumber%5D=2&page%5Bsize%5D=100`.

A `page[size]` above the maximum is reduced rather than rejected, so check `per_page` in the response to see the size you actually got.

### Paging fields in the response

Paged lists return the records in `data`, with the paging fields beside it at the top level:

```json
{
  "data": [ ... ],
  "current_page": 1,
  "last_page": 4,
  "per_page": 30,
  "total": 112,
  "from": 1,
  "to": 30
}
```

- **`current_page`** — the page you received.
- **`last_page`** — the number of the final page.
- **`per_page`** — the page size used for this response.
- **`total`** — how many records match your filters across all pages.
- **`from`** / **`to`** — the position of the first and last record on this page. Both are `null` when the page is empty.

There are more pages while `current_page` is less than `last_page`. A page number past `last_page` returns an empty `data` array, not an error.

### Example: fetch every program

Request the first page with a larger page size:

```bash
curl -G "https://api.getcommunal.com/api/parent_programs" \
  --data-urlencode "page[number]=1" \
  --data-urlencode "page[size]=100" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/json"
```

Then loop until the last page:

```javascript
async function fetchAll(path, params = {}) {
  const results = [];
  let page = 1;
  let lastPage = 1;

  do {
    const query = new URLSearchParams({
      ...params,
      'page[number]': page,
      'page[size]': 100,
    });
    const res = await fetch(`https://api.getcommunal.com/api${path}?${query}`, {
      headers: {
        Authorization: `Bearer ${process.env.COMMUNAL_API_KEY}`,
        Accept: 'application/json',
      },
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);

    const body = await res.json();
    results.push(...body.data);
    lastPage = body.last_page;
    page = body.current_page + 1;
  } while (page <= lastPage);

  return results;
}

const programs = await fetchAll('/parent_programs');
```

The same loop in Python:

```python
import os, requests

def fetch_all(path, params=None):
    results, page = [], 1
    while True:
        query = {**(params or {}), "page[number]": page, "page[size]": 100}
        res = requests.get(
            f"https://api.getcommunal.com/api{path}",
            params=query,
            headers={
                "Authorization": f"Bearer {os.environ['COMMUNAL_API_KEY']}",
                "Accept": "application/json",
            },
        )
        res.raise_for_status()
        body = res.json()
        results.extend(body["data"])
        if body["current_page"] >= body["last_page"]:
            return results
        page += 1
```

### Tips

- Send the same filters and `sort` on every page, or records can be skipped or repeated.
- If records are created or deleted while you page through a list, items can shift between pages. For a full sync, use a fixed sort such as `created_at` where the endpoint offers one, and de-duplicate by `id`.
- Prefer filters over large pages when you only need some records. For example, filter registration opportunities by `filter[parent_program_id]` instead of downloading all of them.

### Endpoints with a different shape

A few list endpoints don't use the paged shape above. For example, `GET /activities/card-deliveries` returns `data` and `total` only. Check each operation's response schema in the **API Reference**.

## Filtering

Many list endpoints accept **query parameters** named `filter[...]` with bracket syntax. Examples from the spec:

- `filter[parent_program_id]` on registration opportunities.
- `filter[program_id]` and `filter[program[parent_program_id]]` on program signups.
- `filter[attendance_sheet_id]` on attendance records.
- `filter[date_from]` / `filter[date_to]` on card delivery activities.

Read the parameter description on each operation for allowed values, comma-separated lists, and special cases (for example empty string to exclude archived rows).

## Related data: `include` and `append`

Several GET operations support:

- **`include`** — comma-separated list of **relationships** to embed (for example `user,program` on program signups, or `signups,parentProgram` on registration opportunities). Allowed values are listed per operation in the reference.
- **`append`** — comma-separated **computed** attributes to add to resources (for example `signup_count`, `audience`) where documented.

Omit these parameters for minimal payloads; add them when you need to avoid N+1 follow-up requests.

## Sorting

Where sorting is supported, the spec documents a **`sort`** query parameter. Conventions include:

- Sortable field names listed on the operation (for example `id`, `created_at`, `event_start_date`).
- Prefix with **`-`** for descending order (example: `-event_start_date`).

## Errors

The OpenAPI **components → responses** define three reusable error shapes:

| HTTP status | Component | Typical meaning |
|-------------|-----------|-----------------|
| 401 | `AuthenticationException` | Missing or invalid API key. Body: `{ "message": "..." }`. |
| 403 | `AuthorizationException` | Authenticated but not allowed to perform the action. Body: `{ "message": "..." }`. |
| 422 | `ValidationException` | Validation failed. Body: `{ "message": "...", "errors": { "field": ["..."] } }`. |

Some endpoints also document **500** responses with operation-specific bodies (for example membership card send). Treat non-2xx responses as errors and log status, body, and correlation identifiers when the API provides them (such as `request_hash` on card send success and error paths where present).

## Idempotency and rate limits

The published OpenAPI does not describe idempotency keys or global rate limits. If your integration retries writes or bursts traffic, coordinate with Communal support for recommended limits and safe retry behavior.

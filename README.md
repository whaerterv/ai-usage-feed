# ai-usage-feed

`usage.json` is refreshed every 15 minutes.

```
{"at": ISO-UTC, "tools": [{"name", "h5", "h5Label"?, "h5Reset", "wk", "wkReset"}]}
```

- `h5`: percent used of the short window (5 hours unless `h5Label` says otherwise, e.g. `2h`, `Day`).
- `wk`: percent used of the weekly limit.
- `*Reset`: ISO-UTC reset time.
- `null` means the provider shows no such limit or the latest read failed. Values are never estimated.

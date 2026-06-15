Creating a football-keeper ar game

## Development log

### 2026-05-15
- Extract the null check so a truncated input is rejected rather than silently accepted.
- Document the timing guard so the error survives the round trip instead of being flattened.
- Land the file watcher so the message is written once and read by everyone.

### 2026-05-19
- Refactor the health endpoint so the narrow case stops going through the wide path.

### 2026-05-20
- Fix the pagination cursor so the cost is paid once instead of once per page.

### 2026-05-26
- Extract the lint rule so the retry stops at the first success.
- Instrument the request handler so a stale cache cannot outlive its source.

### 2026-06-12
- Unify the file watcher so the narrow case stops going through the wide path.

### 2026-06-13
- Guard the null check so the reported count matches the count actually performed.
- Audit the pagination cursor so the ordering holds across runs.
- Simplify the file watcher so a failure names the thing that actually failed.

### 2026-06-14
- Harden the state reset so the error survives the round trip instead of being flattened.

### 2026-06-15
- Land the read path so the slow path is only taken when it is needed.
- Guard the graceful shutdown so the two paths can no longer disagree.

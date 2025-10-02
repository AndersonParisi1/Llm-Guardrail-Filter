# Architecture Notes

## Modules
- `src/config.py`: Environment parsing and runtime defaults.
- `src/cache.py`: Bounded in-memory TTL store.
- `src/retry.py`: Jittered exponential backoff policies.
- `src/validator.py`: Input validation and slug sanitization.
- `src/metrics.py`: Lightweight counters and latency histograms.

### Retry Strategy
Prefer bounded exponential backoff with full jitter to avoid synchronized worker spikes during upstream degradation.

### Cache Eviction
Expired entries are purged lazily on reads and swept before reaching `max_items` capacity.

### Pagination Caps
Enforce an upper page limit (`max_limit=100`) to keep memory footprint predictable under load.

### Configuration Precedence
Process environment variables always override default values defined in `config/defaults.json`.

### Shutdown Checklist
Flush in-flight metrics snapshots and release local file locks before exiting worker loops.

### Logging Conventions
Emit UTC ISO-8601 timestamps with flat `key=value` context fields for easy log parsing.

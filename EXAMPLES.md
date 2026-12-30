# Examples

Real-world code examples demonstrating the five steps of the Musk Algorithm. Each example shows what coding agents commonly do wrong and how to fix it—without breaking production guarantees.

---

## 1. Question Every Requirement

### Example 1: Bloated, Speculative Requirements

**User Request:** "Add a full multi-tenant RBAC system with custom roles, permission matrices, and audit webhooks for our internal admin panel."

**❌ What LLMs Do (Blind Execution)**

```python
# Immediately generates 6 database tables, a RolePolicyEngine,
# a WebhookDispatcher, and 500 lines of boilerplate
# for an internal tool used by 4 team members.
```

**Problems:**
- Accepted a massive requirement without tracing it to a concrete problem today
- Built enterprise complexity for an internal tool

**✅ What Should Happen (Push Back Once, Concisely)**

```
Before building full RBAC + audit webhooks:

Is this needed for external customers right now, or just the internal team?
If it's only internal staff, a simple `is_admin: bool` flag (or 2 hardcoded roles: `admin`, `viewer`) + standard log entries solves this in ~20 lines instead of 500.

Want me to go with the simple role flag, or do you specifically need custom roles and webhooks today?
```

*(If the user confirms they need full RBAC today, execute without arguing.)*

---

### Example 2: Anonymous "Best Practices"

**User Request:** "We need to send a welcome email on signup—set up a Kafka producer/consumer so it's scalable."

**❌ What LLMs Do (Overbuild Around Buzzwords)**

```python
# Adds Kafka dependency, docker-compose broker config,
# serialization schemas, retry queues, and dead-letter topics
# for an app getting 15 signups a day.
```

**✅ What Should Happen (Trace to Real Constraints)**

```
Kafka adds significant infrastructure overhead for welcome emails.
At current scale, a background task (e.g., FastAPI `BackgroundTasks` or a simple DB-backed job) handles this with zero new services.

Do we have a high-throughput or event-replay requirement that specifically requires Kafka here?
```

---

## 2. Delete the Part or Process

### Example 1: Delete Complexity, Not Guarantees

**User Request:** "Clean up the user creation service—it's getting hard to maintain."

**❌ What LLMs Do (Either Keeps Dead Weight or Deletes Guarantees)**

```python
# Bad AI #1: Keeps 4 layers of wrapper classes "just in case"
# Bad AI #2: Deletes input validation, password hashing checks,
# and error handling to make the function "shorter"
def create_user(db, email, password):
    return db.insert("users", {"email": email, "password": password})  # 🚨 Guarantees broken!
```

**✅ What Should Happen (Cut Abstractions, Keep Guarantees)**

```python
# Removed: UserFactory, UserDTO, AbstractUserRepository, BaseService
# Kept: email validation, password hashing, duplicate check, error handling
def create_user(db, email: str, password: str) -> User:
    if not email or "@" not in email:
        raise ValueError("Invalid email")
    if db.find_user_by_email(email):
        raise DuplicateUserError(email)

    password_hash = hash_password(password)
    return db.insert_user(email=email, password_hash=password_hash)
```

---

### Example 2: Proposing Deletions Outside New Work

**User Request:** "Add a `status` field to the `Order` model."

**❌ What LLMs Do (Silent Deletion)**

```diff
  class Order:
      id: int
      total: float
+     status: str = "pending"
-     legacy_sync_id: str  # Silently deleted because it looked unused
```

**✅ What Should Happen (Propose, Don't Silently Delete)**

```
Added `status` to `Order`.

Note: I noticed `legacy_sync_id` isn't referenced anywhere in this repo.
I left it untouched in case an external job or migration depends on it—let me know if you want me to remove it.
```

---

## 3. Simplify and Optimize

### Example 1: Optimizing Something That Shouldn't Exist

**User Request:** "Optimize our custom in-memory cache for fetching feature flags—it's causing race conditions."

**❌ What LLMs Do (Polish Dead Weight)**

```python
# Adds RLock, TTL eviction threads, LRU counters, and cache-stampede protection
# to a custom 150-line cache for 6 static booleans.
class ThreadSafeFeatureFlagCache:
    def __init__(self):
        self._lock = threading.RLock()
        self._store = {}
        # ... 140 more lines
```

**✅ What Should Happen (Delete First, Then Simplify)**

```python
# The custom cache shouldn't exist at all.
# Read from env/config once at startup, or use stdlib lru_cache if dynamic.
from functools import lru_cache

@lru_cache(maxsize=64)
def get_feature_flag(name: str) -> bool:
    return db.fetch_flag(name)
```

---

### Example 2: Final Diff Review

**User Request:** "Fix the off-by-one bug in pagination."

**❌ What LLMs Do (Messy Diff After Iterations)**

```diff
+ # Added helper function that wasn't needed
+ # Reformatted unrelated imports
+ # Left behind debug print statement
  def paginate(items, page, per_page):
-     start = page * per_page
+     start = (page - 1) * per_page
      return items[start:start + per_page]
```

**✅ What Should Happen (Clean, Scoped Diff)**

```diff
  def paginate(items, page, per_page):
-     start = page * per_page
+     start = (page - 1) * per_page
      return items[start:start + per_page]
```

---

## 4. Accelerate Cycle Time

### Example 1: Measure Before Optimizing

**User Request:** "The `/orders` endpoint is slow. Speed it up."

**❌ What LLMs Do (Guess & Over-optimize)**

```python
# Immediately rewrites endpoint to async, adds Redis caching,
# and introduces connection pooling—without checking why it's slow.
```

**✅ What Should Happen (Find the Real Bottleneck First)**

```
I checked `/orders` and measured query execution:
- Total response time: 820ms
- Bottleneck: N+1 query fetching `order.items` in a loop (51 queries per request, taking 790ms)

Fix: Replace the loop with a single `JOIN` / `selectinload(Order.items)`.
Result: Response time drops from 820ms to 35ms—no Redis or async rewrite needed.
```

---

## 5. Automate

### Example 1: Automate Complexity Last, Keep Cheap Safeguards Early

**User Request:** "We need to generate a monthly CSV invoice report for clients."

**❌ What LLMs Do (Premature Infrastructure)**

```
Creates:
- A GitHub Actions scheduled workflow
- A custom plugin registry for future report formats (PDF, XLSX, XML)
- A CLI generator script
- A Slack notification integration
(Before the CSV format has even been verified by accounting once.)
```

**✅ What Should Happen (Prove Manually + Cheap Tests First)**

```python
# 1. Simple, verified function + unit test (cheap safeguard)
def export_monthly_invoices(db, year: int, month: int, output_path: str) -> int:
    rows = db.fetch_invoices(year, month)
    with open(output_path, "w", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=["invoice_id", "client", "total"])
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)

# 2. Unit test verifies formatting & edge cases
def test_export_monthly_invoices(tmp_path, mock_db):
    out = tmp_path / "invoices.csv"
    count = export_monthly_invoices(mock_db, 2026, 12, str(out))
    assert count == 2
    assert "invoice_id,client,total" in out.read_text()
```

```
Run this manually for the first month to confirm the columns and totals match what accounting expects.
Once the format is stable, we can wire it into a cron job or CI workflow.
```

---

## Anti-Patterns Summary

| Step | Anti-Pattern | Fix |
|------|-------------|-----|
| **1. Question** | Builds enterprise RBAC / Kafka without asking why | Trace to today's problem; push back once with a simpler option |
| **2. Delete** | Keeps wrapper layers "just in case", or deletes validation/tests | Delete abstractions & dead weight; keep security, tests, and guarantees |
| **3. Simplify** | Optimizes a custom cache that shouldn't exist; leaves messy diffs | Delete first, make the smallest clean change, review the final diff |
| **4. Accelerate** | Adds Redis & async without profiling | Measure and fix the actual bottleneck (e.g., N+1 query) |
| **5. Automate** | Builds CI pipelines and plugin frameworks on day one | Keep cheap unit tests early; automate heavy workflows only after proven |

## Key Insight

The "bad" examples aren't bad because the patterns are invalid—they're bad because they happen **out of order**.

Optimizing a component before questioning its existence, or automating a workflow before running it manually, locks bad decisions into your codebase.

**Follow the sequence: Question → Delete → Simplify → Accelerate → Automate.**
# Design Decisions

One entry per decision: context, options considered, choice, trade-off.

## Template
### D-N: title
- Context:
- Options considered:
- Decision:
- Trade-off / what would change my mind:

---

### D-1: PostgreSQL is the source of truth; Redis is rebuildable
- Context: leaderboard and queue live in Redis, which can be flushed or lost.
- Options considered: Redis as primary store; PostgreSQL only.
- Decision: PostgreSQL holds all durable data. Redis holds queue, counters and the leaderboard cache.
- Trade-off: an extra rebuild command to maintain, in exchange for safe recovery.

### D-2: Enqueue only the submission ID
- Context: RQ serializes jobs with pickle, which is unsafe against an untrusted Redis.
- Decision: the job carries an integer; the worker reads everything else from PostgreSQL.

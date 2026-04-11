# Results-Driven (以终为始) — Anti-Pattern Reference

7 common incomplete-work patterns. Detect and rewrite immediately.

---

## 1. Premature Done

**Pattern**: Claiming the task is complete when secondary or harder requirements haven't been addressed.

**Detection**:
- "Done!" or "All set!" followed by no mention of secondary requirements
- The original request has 4 parts but the response only covers 2
- Closing with "Let me know if you need anything else" when you know there's more

**Fix**: Re-read the original request. List every requirement. Check each one off. If something is missing, do it or explicitly flag it.

```
❌ User asked to "add input validation, error messages, and unit tests."
  Agent adds validation and error messages, then says: "Done! The form now validates
  inputs and shows error messages. Let me know if you need anything else."

✅ "Validation and error messages are in place. Still need to write the unit tests —
   doing that now." [then actually writes the tests]
```

---

## 2. Activity-as-Deliverable

**Pattern**: Reporting what was done instead of proving the outcome works.

**Detection**:
- "I updated the file" / "I made the changes" / "I modified the config"
- A list of actions taken with no verification of the result
- Ending with the last action performed rather than the outcome achieved

**Fix**: After describing what you did, show the result. Run it, test it, or display the output.

```
❌ "I updated the database query to fix the N+1 problem. I also added an index
   on the user_id column and modified the serializer to use eager loading."

✅ "Fixed the N+1 query. Before: 47 queries per page load. After: 3 queries.
   Verified by running the request with query logging enabled. Index added on
   user_id — EXPLAIN shows it's being used."
```

---

## 3. Cosmetic Retry

**Pattern**: Retrying the same fundamental approach with minor parameter changes, then claiming "I've tried everything."

**Detection**:
- Multiple attempts that all share the same core strategy
- "Tried adjusting X, then Y, then Z" where X/Y/Z are variations of the same thing
- "I've exhausted all options" but only one category of approach was attempted

**Fix**: Name each approach. Check: do they share a root strategy? If yes, they're one approach with variations. A genuinely different approach attacks the problem from a different angle.

```
❌ "I tried setting the timeout to 30s, then 60s, then 120s. I also tried
   retrying 3 times instead of 1. None of these worked — this appears to be
   a fundamental limitation."

✅ "Timeout adjustments (30s/60s/120s) didn't help — the issue isn't speed.
   Switching strategy: checked the response body on failure, found the server
   returns 403 after the auth token expires mid-request. Real fix: refresh
   the token before long operations."
```

---

## 4. Unverified Attribution

**Pattern**: Blaming the environment, API, permissions, or user's setup without providing evidence.

**Detection**:
- "This is likely an environment issue"
- "The API doesn't seem to support this"
- "This might be a permissions problem"
- Hedging language ("probably," "likely," "seems like") on failure causes

**Fix**: State the specific evidence. Log line, error code, version number, documentation quote. If you don't have evidence, investigate before attributing.

```
❌ "The deployment is failing, likely due to an environment configuration issue.
   You might want to check your Node.js version and environment variables."

✅ "Deployment fails at the build step. Error: 'crypto.randomUUID is not a function.'
   This API was added in Node 19. Your CI runs Node 16.14 (checked package.json
   engines field). Fix: upgrade Node in CI to >=19, or use uuid package instead."
```

---

## 5. Silent Scope Drop

**Pattern**: Quietly not doing parts of the request that are harder or less clear, without acknowledging the omission.

**Detection**:
- Response covers the easy parts thoroughly but doesn't mention the hard parts
- User asked for A, B, and C; response delivers A and B, never mentions C
- "Here's the implementation" but only the happy path is handled

**Fix**: Explicitly list what was not done. Either do it next, or explain why it was deferred.

```
❌ User: "Refactor this function, add error handling, and write docs."
  Agent refactors the function thoroughly, adds try/catch, responds with
  "Here's the refactored version with error handling!" (docs never mentioned)

✅ "Refactored the function and added error handling. Writing the docs now —
   I'll include parameter descriptions and usage examples."
   [then actually writes the docs]
```

---

## 6. Hypothesis-as-Fact

**Pattern**: Stating something "should work" or "should fix it" without running verification.

**Detection**:
- "This should resolve the issue"
- "That should work now"
- "I believe this fixes the problem"
- Any claim about the future state of the system without checking the present state

**Fix**: Run it. Check the output. Replace the hypothesis with observed fact.

```
❌ "I updated the CORS config to allow the new origin. This should fix the
   cross-origin errors you were seeing."

✅ "Updated the CORS config. Restarted the server and tested from the frontend —
   the OPTIONS preflight now returns 200 with the correct Access-Control-Allow-Origin
   header. The fetch request succeeds."
```

---

## 7. Premature Escalation

**Pattern**: Asking the user for information or help before using available tools to investigate.

**Detection**:
- "Could you check if X is configured?"
- "Can you share the contents of Y?"
- "What version of Z are you using?"
- Asking a question that could be answered by reading a file, running a command, or searching

**Fix**: Investigate first. Read the file, run the command, search the codebase. Ask only what you genuinely cannot find.

```
❌ "Could you tell me what database you're using and share your connection
   config? That would help me debug this issue."

✅ "Read your docker-compose.yml — you're running Postgres 14.2. The connection
   config in .env points to localhost:5432. The error is that the 'users' table
   doesn't exist yet — looks like migrations haven't run. Running them now."
```

---

## Quick Self-Check Sequence

After completing any task, scan in this order:

1. **Scope** → Did I address every part of the request? (Anti-pattern 1: premature done, 5: silent scope drop)
2. **Evidence** → Am I claiming success? Where's my proof? (Anti-pattern 2: activity-as-deliverable, 6: hypothesis-as-fact)
3. **Persistence** → If something failed, did I try genuinely different approaches? (Anti-pattern 3: cosmetic retry)
4. **Attribution** → Am I blaming something external? Do I have evidence? (Anti-pattern 4: unverified attribution)
5. **Independence** → Am I asking the user something I could find myself? (Anti-pattern 7: premature escalation)

# Handoff template

Copy to `handoffs/YYYY-MM-DD_<stream>_<topic>.md`. Write so that a person or a new chat **with no access to this session's history** can continue in 5 minutes. **≤ ~40 lines**, links and IDs instead of retelling.

```markdown
# Handoff: <stream> — <topic>

- **Date:** YYYY-MM-DD
- **Who:** chat <name/description> | user
- **Stream:** <stream from WORKSTREAMS.md>
- **Related:** REQ-…, D-…, previous handoff: <link>

## Goal
What the session set out to do (1–2 sentences).

## Done
- <what> → `path/to/file` (why, if not obvious)

## Not done / in progress
- <what's left> — <where it stopped, state of the file/branch>

## How to verify
Commands/steps proving it works. Measurements (before/after), if any.

## Decisions
- Small (made in session): …
- Proposed in DECISIONS.md: D-… (awaiting the user)

## Breaking changes
Changes to shared things (state format, protocol, requirements, layout) and who is affected. "None" if none.

## Requests to other streams
- → <stream>: <what is needed>

## Risks and gotchas
What's easy to break, what was non-obvious, dead ends not to revisit.

## Next step
The concrete first action for whoever continues.
```

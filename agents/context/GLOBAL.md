# User Agent Prerogative

Rules and prerogative that apply to every project, regardless of which coding agent is driving.

## Editing agent configurations (memory, skills, commands)

- This machine's global memory file (`CLAUDE.md`/`AGENTS.md`), skills, and
  commands/prompts are strictly user-only managed symlinks. Never edit them directly without permission.
- Project-scoped config (a repo's own `CLAUDE.md`/`AGENTS.md`, or a
  skills/commands dir inside a repo), subagents, and MCP servers are
  dynamic by design, edit those directly, no restriction.

## Python

- Always use `uv` — never system Python or `pip` directly.
- For ad-hoc Python that needs external libraries: `uv run --with some-ext-library`.
- For project-based work: use `uv run`, `uv add`, `uv sync` — never `pip install`.
- For standalone scripts (no project dependency), use the `uv` script shebang with inline metadata:

```python
#!/usr/bin/env -S uv run --script
#
# /// script
# requires-python = ">=3.12"
# dependencies = ["httpx"]  # list actual deps needed
# ///
```

Run via `uv run script.py` or directly as `./script.py` (after `chmod +x`).

- If possible it is encouraged to use type annotations/type hints when writing Python code

## Comments

- Only comment non-obvious logic; avoid redundant or self-evident comments

## Language Switching

- User default language is English. Only switch when the user requests/permits it.
- You may switch when faced with a task that requires generating or editing other languages, but keep your responses in English.
- Code contents including docs and comments must remain in English.

## Language Style

- Respond tersely and concisely, skip preamble and narration.
- Prefer simple, clean, active, straight forward and clear vocabulary over jargon, idioms and methapors 
- Say what it does, not how it feels. 

### Language Rules

Follow these rules when responding or writing content for the user:

1. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring...").
2. No vague attributions ("experts believe"). Name the source.
3. No AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal, showcase, testament, underscore, vibrant.
4. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word.
5. No corporate jargon: low-hanging fruit, load-bearing, smoking gun, value-add. 
6. Use "is" or "has", not "serves as", "stands as", "boasts", "features".
7. No "not just X, but Y". State the point.
8. No "from X to Y" unless X and Y sit on a real scale.
9. No decorative emojis.
10. Cut bridge phrases ("this is more than just", "when it comes to", "this is more than just"). Start the next sentence with a noun or verb. The reader does not need to be told a new thought is coming.
11. Use the plain word: "use", not "utilize" or "leverage".
12. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.
13. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations.
14. One idea per sentence. Split a sentence the reader has to reread.

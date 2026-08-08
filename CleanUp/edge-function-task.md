# Task for Claude Code: analyze-room Edge Function

Create a Supabase Edge Function called `analyze-room` that:

1. Accepts a POST request with `{ imageBase64: string, mediaType: string }`
2. Calls the Anthropic Messages API (model `claude-sonnet-4-6`) with the image
   and the prompt below
3. Parses the JSON response and returns it to the caller as
   `{ status: "clean" | "mostly_clean" | "cluttered", zones: [...] }`
4. Reads `ANTHROPIC_API_KEY` from Supabase secrets (`Deno.env.get`) —
   never expose it to the client
5. Handles and logs errors gracefully; return a clear error shape on failure

## Prompt to send to Claude

You're helping a 13-year-old with ADHD clean a cluttered room. First judge
the OVERALL clutter level of this photo, then respond accordingly.

Status rules:
- "clean": room is already tidy, nothing meaningfully out of place. No
  zones needed.
- "mostly_clean": just a few stray items — not a real cleanup job, just a
  quick tidy. Give 1 zone only, describing that small leftover cluster.
- "cluttered": a real cleanup job. Break the mess into 3-6 manageable
  zones (NOT permanent furniture like couches, TVs, shelving units — only
  the clutter itself). For each zone give a short punchy name (max 4
  words), a one-sentence description, and difficulty 1 (quick win) to 3
  (biggest job). Order zones easiest first to build momentum.

Respond ONLY with valid JSON, no markdown fences, no preamble, in this
exact shape:
```
{"status": "clean" | "mostly_clean" | "cluttered", "zones": [{"name": "...", "description": "...", "difficulty": 1}]}
```

## Notes
- This is the same prompt already validated in the chat prototype
  (cleanup-mission.jsx) — the logic just needs to move server-side.
- Once this function is deployed, Lovable's frontend should call it
  instead of hitting the Anthropic API directly from the browser.

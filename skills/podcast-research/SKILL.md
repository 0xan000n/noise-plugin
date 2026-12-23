---
name: podcast-research
description: Use when the user asks what was said on a podcast, wants quotes from podcast episodes, an episode summary or transcript, details about a podcast show, host or guest, shows similar to one they like, or which topics and stories podcasts are discussing. Explains which Noise tool fits each question and how to quote and link the results.
---

# Podcast research with Noise

The Noise tools read the public Noise podcast catalog at bringnoise.com. They are read-only: they never follow, vote, post or change anything.

## Pick the tool

- An open question to research: `search` finds moments, episodes, shows and people in one go; `fetch` reads the results worth it (an excerpt with the episode's summary, chapters and quotes). Cite each result's `url`.
- Who said something, or what was said about a subject: `search_transcripts`. Narrow with `show`, `episode`, `speaker`, `role` (host or guest) or `days` when the user names them; `search` has no filters.
- A show by name: `list_shows` with a word from the name, then `get_show` for hosts, about text and the newest episodes.
- A show's episodes: `list_episodes` (newest first, page with `offset`).
- One episode: `get_episode` for show notes and chapters, `get_episode_summary` for a summary, takeaways and quotes, `search_transcripts` with `episode` for the moments in it. The tools don't return whole transcripts: when the user wants the full text, give them the `transcriptPage` link.
- A person: `search_people`, then `get_person` for a sourced bio and the episodes they speak in.
- Shows like one the user names: `find_similar_shows`.
- What podcasts are discussing: `list_topics` and `get_topic`. Rising stories: `list_trends` and `get_trend`.
- Whether a show is covered at all: `get_catalog_summary`.

Ids and slugs come from earlier answers (for example `science-friday` or `the-diary-of-a-ceo-with-steven-bartlett-19`). A bringnoise.com address also works where the tool says so.

## Quote and link

- Quote the transcript line as returned, with its `cite` line, and give the `link`. A link ending in `#t=<seconds>` plays from that moment.
- Transcripts are machine-written and speaker names are matched by AI, so say so when a quote matters and suggest the user check the linked moment.
- If a search returns nothing, say that Noise has no matching line in the shows it has transcribed. Do not fill the gap with a made-up quote.
- Topic and trend counts describe the Noise archive, not every podcast. "Earliest" means earliest in this archive.

## If the Noise tools are missing

This skill expects the Noise MCP server: `https://api.bringnoise.com/mcp` (Streamable HTTP, no key). If its tools are not connected, ask the user to add that server, or read the same data over HTTPS from the public API at `https://api.bringnoise.com/v1` (no key). For example:

- Search what was said: `GET https://api.bringnoise.com/v1/transcripts/search?q=<words>`
- Coverage: `GET https://api.bringnoise.com/v1/transcripts/summary`
- Topics and trends: `GET https://api.bringnoise.com/v1/topics` and `GET https://api.bringnoise.com/v1/trends`

The full spec is at https://bringnoise.com/openapi.json. Every answer is an envelope: `{ success, data, message, error }`.

## Limits

Calls are limited per address (120 tool calls and 20 searches a minute). If a tool answers that the limit was reached, wait the number of seconds it gives before trying again, and tell the user.

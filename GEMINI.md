# Noise: podcast transcripts and catalog

This extension connects the Noise MCP server (`https://api.bringnoise.com/mcp`). Its 16 tools read the public Noise podcast catalog at bringnoise.com. They are read-only. They never follow, vote, post or change anything. No key or sign-in is needed.

## Pick the tool

- A question to research: `search`, then `fetch` the results worth reading.
- Who said something, or what was said about a subject: `search_transcripts`. Narrow with `show`, `episode`, `speaker`, `role` (host or guest) or `days`.
- A show by name: `list_shows`, then `get_show`. Its episodes: `list_episodes`.
- One episode: `get_episode` (show notes, chapters), `get_episode_summary` (summary, takeaways, quotes), `search_transcripts` with `episode` (the moments in it). For the full text give the `transcriptPage` link; no tool returns a whole transcript.
- A person: `search_people`, then `get_person`.
- Shows like one the user names: `find_similar_shows`.
- What podcasts are discussing: `list_topics`, `get_topic`. Rising stories: `list_trends`, `get_trend`.
- Whether a show is covered at all: `get_catalog_summary`.

## Quote and link

- Quote transcript lines as returned, with their `cite` line and `link`. A link ending in `#t=<seconds>` plays from that moment.
- Transcripts are machine-written and speaker names are matched by AI. Say so when a quote matters.
- If a search returns nothing, say Noise has no matching line in the shows it has transcribed. Do not invent a quote.
- Topic and trend counts describe the Noise archive, not every podcast.

## Limits

120 tool calls and 20 searches a minute per address. If a tool says the limit was reached, wait the seconds it gives and tell the user.

Support: https://bringnoise.com/support

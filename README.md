# Noise plugin

Search podcast transcripts, topics and trends; read shows, episodes and guests. Read-only, no key.

[Noise](https://bringnoise.com) is a podcast transcript and catalog product made by dLogos, Inc. It keeps speaker-labeled, time-coded transcripts of podcast episodes, with the shows, episodes, hosts and guests around them. This repository connects AI assistants to Noise through its remote MCP server, and adds a skill that tells the assistant which tool fits each question and how to quote the results.

- MCP server: `https://api.bringnoise.com/mcp` (Streamable HTTP, no auth, 16 read-only tools)
- MCP Registry name: `com.bringnoise/noise`
- Docs: https://bringnoise.com/docs/mcp
- REST API: https://bringnoise.com/docs ([OpenAPI 3.1](https://bringnoise.com/openapi.json), [apis.json](https://bringnoise.com/apis.json), [llms.txt](https://bringnoise.com/llms.txt))

Every answer carries a bringnoise.com link and a cite line, so each quote can be checked at the source. Links ending in `#t=<seconds>` play from that moment.

## Tools

All 16 tools are read-only. None of them follow, vote, post or change anything. They return moments, summaries and links, not whole transcripts: an episode's full transcript is on its bringnoise.com page, linked as `transcriptPage`.

| Tool | Title | What it does |
| --- | --- | --- |
| `search` | Search Noise | Search podcasts for a question, a subject or a name: moments that were said in episodes, whole episodes, shows and the people heard on them. With `fetch`, the pair ChatGPT's deep research uses. |
| `fetch` | Read a search result | Read one result of `search`. A moment: the lines around it, with the episode's summary, chapters and quotes. An episode, a show or a person: what Noise has about it, with links. |
| `search_transcripts` | Search podcast transcripts | Find moments in podcast episodes where something was said, by words and by meaning, across every show or inside one show or episode. |
| `list_shows` | List podcast shows | Shows on Noise, optionally filtered by a word in the name, tagline, category, topics or host names. |
| `get_show` | Get a podcast show | One show: hosts (with their person page when Noise has one), about text, category, topics, official links, how many episodes Noise has and the 10 newest with links. |
| `list_episodes` | List a show's episodes | Episodes of one show, newest first, with release date, length, guests, page link and cite line. |
| `get_episode` | Get a podcast episode | One episode: show, release date, length, guests, the show notes text, chapters with links that play from each chapter, page link and cite line. |
| `get_episode_summary` | Get an episode summary | What an episode is about, from its transcript: summary, key takeaways, chapters, notable quotes (each with a link that plays from it), the speakers, and the people, companies and topics mentioned most. |
| `search_people` | Search people heard on podcasts | Hosts and guests who speak on shows on Noise: name, one-line headline, the shows they are heard on, how many episodes, when last heard, and their person page. |
| `get_person` | Get a person heard on podcasts | One person: headline, a short bio with its sources, official links, photo with credit, and every episode they speak in with one line they said there (link plays from it). |
| `find_similar_shows` | Find similar podcast shows | Shows that talk about the same things as a given show, closest first, with a similarity score and page links. |
| `get_catalog_summary` | Get the Noise catalog summary | How much Noise has transcribed right now: episodes, transcript lines and shows, with episodes per show and links. |
| `list_topics` | List podcast topics | What podcasts are discussing: topics grouped by pillar (science, business, politics and more), each with how many episodes and shows covered it in the last 180 days, a 12-week line (distinct shows per week, never raw mentions) and its best recent moment. |
| `get_topic` | Get a podcast topic | One topic: weekly and monthly counts of shows and episodes, verbatim moments from this week, this month and earlier (the speaker's own line, a link that plays from that second, a cite line), landmark episodes, the voices and shows that cover it most, related topics. |
| `list_trends` | List rising podcast trends | Stories rising in the share of podcasts talking about them (last 4 complete weeks against the 8 before, a show counts once a week): label (Breakout, Rising, Spike), lift, 12-week line and the earliest line in Noise's archive. |
| `get_trend` | Get a podcast trend | One trend: its terms, weekly counts, the earliest line in Noise's archive and the first line of the current surge (verbatim, with link and cite), the shows that picked it up after with the days between, recent lines and related topics. |

## Install

### Claude Code

```
/plugin marketplace add 0xan000n/noise-plugin
/plugin install noise-podcasts@bringnoise
```

This adds the `noise` MCP server and the `podcast-research` skill. To add only the server:

```
claude mcp add --transport http noise https://api.bringnoise.com/mcp
```

### Claude.ai and Claude Desktop

Settings, then Connectors, then Add custom connector. Name it Noise and paste `https://api.bringnoise.com/mcp`. Leave the OAuth fields empty.

### ChatGPT

Go to [ChatGPT Plugins](https://chatgpt.com/plugins), select the plus button, then Add custom MCP server. Name it Noise, use the URL `https://api.bringnoise.com/mcp`, and choose no authentication.

### Codex

```
codex plugin marketplace add 0xan000n/noise-plugin
```

Then install Noise from the `bringnoise` marketplace in the plugin browser. To add only the server, put this in `~/.codex/config.toml`:

```toml
[mcp_servers.noise]
url = "https://api.bringnoise.com/mcp"
```

### Gemini CLI

```
gemini extensions install https://github.com/0xan000n/noise-plugin
```

The extension adds the `noise` server (Streamable HTTP, `httpUrl`) and loads `GEMINI.md` as context.

### VS Code

[Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522noise%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapi.bringnoise.com%252Fmcp%2522%257D)

Or open this link: `vscode:mcp/install?%7B%22name%22%3A%22noise%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.bringnoise.com%2Fmcp%22%7D`

Or add it to `.vscode/mcp.json`:

```json
{
  "servers": {
    "noise": { "type": "http", "url": "https://api.bringnoise.com/mcp" }
  }
}
```

### Cursor

[Add to Cursor](https://cursor.com/install-mcp?name=noise&config=eyJ1cmwiOiJodHRwczovL2FwaS5icmluZ25vaXNlLmNvbS9tY3AifQ%3D%3D)

Or open this link: `cursor://anysphere.cursor-deeplink/mcp/install?name=noise&config=eyJ1cmwiOiJodHRwczovL2FwaS5icmluZ25vaXNlLmNvbS9tY3AifQ==`

Or add it to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "noise": { "url": "https://api.bringnoise.com/mcp" }
  }
}
```

### Windsurf

Add it to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "noise": { "serverUrl": "https://api.bringnoise.com/mcp" }
  }
}
```

### Replit

Open [replit.com/integrations](https://replit.com/integrations) and add a server under MCP Servers. Name it Noise, use the URL `https://api.bringnoise.com/mcp`, leave the headers empty, then select Test & Save.

### OpenAI Responses API

```python
from openai import OpenAI

client = OpenAI()
response = client.responses.create(
    model="gpt-5",
    tools=[{
        "type": "mcp",
        "server_label": "noise",
        "server_url": "https://api.bringnoise.com/mcp",
        "require_approval": "never",
    }],
    input="What have podcast guests said about sleep and caffeine? Quote them with links.",
)
print(response.output_text)
```

### Agent Skills (any agent)

```
npx skills add 0xan000n/noise-plugin
```

This installs the `podcast-research` skill. It works best with the MCP server connected. Without it, the skill points the agent at the public REST API.

### Any other MCP client

Use the URL `https://api.bringnoise.com/mcp` with the Streamable HTTP transport and no auth.

## What is in this repository

| Path | For |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code plugin and marketplace |
| `.mcp.json` | MCP server for Claude Code and Codex |
| `plugin.json`, `mcp.json` | Portable [Agent Plugins](https://agent-plugins.org) manifests, read by ChatGPT and Codex |
| `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json` | Codex compatibility manifest and repo marketplace |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `skills/podcast-research/SKILL.md` | Agent skill ([agentskills.io](https://agentskills.io) format) |
| `apis.json` | API index ([APIs.json](https://apisjson.org)) |
| `glama.json` | Glama maintainers |
| `llms.txt` | Short map of this repository for language models |
| `assets/` | Icon and logo |

## Limitations

- Transcripts are machine-written, and speaker names are matched by AI. Words and names can be wrong. Check the linked moment before you rely on a quote.
- Coverage is limited to the shows Noise has transcribed, mostly English-language podcasts. Use `get_catalog_summary` to see what is covered.
- Not every episode has a summary yet. Sponsor reads are left out.
- Topic and trend counts describe the Noise archive, not every podcast. "Earliest" means earliest in this archive.
- Rate limits per address: 120 MCP calls a minute, 20 transcript searches and 60 episode summaries a minute. Over a limit the server answers with a wait time.

## Support

- Support: https://bringnoise.com/support
- Privacy: https://bringnoise.com/privacy
- Terms: https://bringnoise.com/terms

Noise is made by dLogos, Inc. This repository is under the MIT License. Use of the Noise service is under its [Terms](https://bringnoise.com/terms).

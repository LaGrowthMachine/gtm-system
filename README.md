# GTM Skills for Claude

> The open-source GTM toolkit for Claude: skills and an MCP server to run outbound from the chat.

Source your next list, turn a LinkedIn post's engagers into a campaign, write multichannel LinkedIn and email campaigns, pressure-test them against what already converted, rank your live campaigns by revenue, and handle every reply. Each skill works on its own with any stack. Connect the **La Growth Machine** MCP and Claude acts inside your workspace: it imports audiences, pulls your inbox, and sends your replies. Free, open source, MIT licensed.

[Browse skills](#skills) · [Quick start](#install-everything-in-one-command) · [Skills library](https://lagrowthmachine.com/claude-skills/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=hero-skills-library) · [MCP server](https://lagrowthmachine.com/mcp/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=hero-mcp) · [MCP Toolkit](https://lagrowthmachine.com/mcp-toolkit/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=hero-mcp-toolkit) · Built by [La Growth Machine](https://lagrowthmachine.com/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=hero-brand)

---

## Who it's for

- RevOps and SalesOps wiring outreach into the CRM and the rest of the stack
- GTM and Growth Engineers automating the prospecting workflow
- Heads of Sales and Marketing, and CROs, who want qualified pipeline without the busywork
- Founders running their own outbound

## Agents

An agent works inside the La Growth Machine app and waits for your green light. There is nothing to install.

| Agent | What it does |
|---|---|
| [Reply Agent](agents/reply-agent/README.md) (beta) | Drafts an answer for every lead who replies, on LinkedIn and email. You approve, it learns. Runs on your La Growth Machine account. |

## Skills

Each skill is one `SKILL.md` that runs a whole job, with what it needs inside its folder. They work in Claude
(claude.ai, the desktop app, Cowork), Claude Code, Cursor, Codex and any AI assistant that reads a `SKILL.md`.

### LGM Skills

They act in your La Growth Machine workspace through the MCP, so they need a La Growth Machine account. On the first run, each one asks what you sell and to whom
(`context/offer.md`).

| Skill | Category | What it does |
|---|---|---|
| [Sourcing skill](skills/sourcing-skill/SKILL.md) | Fuel my pipeline | Finds the right people from a search, a post, a list or the yeses of a past campaign, reads every profile and keeps the matches with a reason, in an audience ready for your next campaign. Contacts nobody. |
| [Hiring Signal skill](skills/hiring-signal-skill/SKILL.md) | Fuel my pipeline | Finds the companies hiring for the roles you watch and the person who owns the hire, then writes each message from the job post. Uses Apify for the job posts. |
| [Outreach skill](skills/outreach-skill/SKILL.md) | Get qualified meetings | Takes your leads from any source and your offer, keeps the ones that fit, picks LinkedIn, email or both, writes a message for each lead and builds the campaign as a draft in La Growth Machine. You launch. |
| [Performance skill](skills/performance-skill/SKILL.md) | Get qualified meetings | Every Monday, your campaigns on target, to watch or to fix, the replies to answer first and the first fix with the weak step already rewritten. |
| [Analysis skill](skills/analysis-skill/SKILL.md) | Get qualified meetings | Answers any question on your full outreach history with your numbers and one next step. Read-only. |
| [Nurture skill](skills/nurture-skill/SKILL.md) | Catch every opportunity | Re-opens the "not now" replies with the right content. Matches each lead with your own case studies and articles, writes it onto the lead and fills a 6-week nurture campaign. Also works from any outreach tool's CSV. |

### Standalone skills

They work on their own, with any stack.

| Skill | Category | What it does |
|---|---|---|
| [won-deal-icp-finder](skills/won-deal-icp-finder/SKILL.md) | Fuel my pipeline | Audit your biggest closed-won deals to find your proven ICP and a look-alike target list |
| [outreach-icp-finder](skills/outreach-icp-finder/SKILL.md) | Fuel my pipeline | Find your proven ICP from the outreach you already ran: who replies and shows interest, who to stop contacting. From La Growth Machine or any outreach tool's export |
| [sales-nav-search-builder](skills/sales-nav-search-builder/SKILL.md) | Fuel my pipeline | Turns a plain-language ICP into a precise Sales Navigator search URL, with boolean strings, role normalization and noise exclusion |
| [post-to-campaign](skills/post-to-campaign/SKILL.md) | Fuel my pipeline | Turns a LinkedIn post into a draft campaign: its likers and commenters in one audience, a sequence written from the post's idea |
| [multichannel-campaign-builder](skills/multichannel-campaign-builder/SKILL.md) | Get qualified meetings | Writes a full LinkedIn and email sequence from a brief (3 angles, then every message) and can build it as a draft campaign |
| [campaign-challenger](skills/campaign-challenger/SKILL.md) | Get qualified meetings | Benchmarks a campaign against your history with a 12-dimension score and the top 3 fixes, or ranks all your campaigns by the pipeline they drove (with HubSpot) |
| [reply-draft-assistant](skills/reply-draft-assistant/SKILL.md) | Catch every opportunity | Drafts the answer to each reply from the full thread and sends it once you approve. The [Reply Agent](agents/reply-agent/README.md) does it for you in the app |
| [objection-analyzer](skills/objection-analyzer/SKILL.md) | Catch every opportunity | Ranks the objections in your replies, grades how each was handled and writes the battle cards |

---

## Install everything in one command

The fastest way: install all the GTM skills **and** the LGM MCP server (so Claude can act inside your La Growth Machine workspace) in one go.

```bash
curl -fsSL https://raw.githubusercontent.com/LaGrowthMachine/gtm-system/main/install.sh | sh
```

This installs:

- **The GTM skills** — for Claude Code, Cursor, and Codex (`skills.sh.json` points the installer to `skills/`; the sub-skills inside a skill install with it, never on their own) (via the [Vercel Labs `skills`](https://github.com/vercel-labs/skills) CLI under the hood)
- **The LGM MCP** — registered with Claude Code via `claude mcp add --scope user --transport http` (user scope → config stored in `~/.claude.json`, available in every project). No API key to copy: on first use a browser tab opens to sign in to La Growth Machine (OAuth). New to LGM? You can create a free account from that tab.

The script is idempotent — re-running it is safe. Want to review before running?

```bash
curl -fsSL https://raw.githubusercontent.com/LaGrowthMachine/gtm-system/main/install.sh -o lgm-install.sh
less lgm-install.sh
sh lgm-install.sh
```

**Prerequisites:** [Claude Code](https://claude.com/product/claude-code) (or [Cursor](https://cursor.sh), [Codex](https://github.com/openai/codex), [Amp](https://ampcode.com), any other supported agent) and Node.js ≥ 18.

---

## Other ways to install

### Install one skill at a time

If you only need a specific skill (no MCP), use the [Vercel Labs `skills`](https://github.com/vercel-labs/skills) CLI directly:

```bash
npx skills add LaGrowthMachine/gtm-system/skills/sourcing-skill
npx skills add LaGrowthMachine/gtm-system/skills/won-deal-icp-finder
```

Replace the path with any skill above. Add `-g` for a global install. Works with Claude Code, Cursor, Codex, Amp + 30 other agents.

### Manual install

Clone the repo and copy the skill folder yourself:

```bash
git clone https://github.com/LaGrowthMachine/gtm-system.git
cd gtm-system
cp -r skills/sourcing-skill ~/.claude/skills/
```

### LGM MCP on Claude.ai (web)

Claude.ai accepts HTTP MCP connectors natively. Add the LGM MCP manually:

> Settings → Connectors → Add custom connector → `https://mcp.lagrowthmachine.com`

Then upload a skill's folder (zipped) and ask Claude, e.g. *"Find RevOps leaders in EMEA SaaS and build me an audience."*

---

## La Growth Machine MCP

These skills work with any outreach stack. Install the **LGM MCP** to execute the operational steps natively from Claude — no copy-pasting between tools.

**[See the full MCP page →](https://lagrowthmachine.com/mcp/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=mcp-section)**

| Skill | Without LGM MCP | With LGM MCP |
|---|---|---|
| The LGM Skills | Not usable: they act in your La Growth Machine workspace | Read, sort, write and build campaigns, always waiting for your go before anything goes out |
| won-deal-icp-finder | Works on a HubSpot export you paste | Pulls deals live, attribution clean |
| outreach-icp-finder | Works on a CSV export from any outreach tool | Pulls campaign outcomes, lead attributes and real reply threads live, then turns the ICP into an audience |
| sales-nav-search-builder | Gives you the search URL to paste | Imports the search into an audience |
| post-to-campaign | Writes the sequence, ready to paste | Imports the post's engagers and builds the draft campaign |
| multichannel-campaign-builder | Writes every message, ready to copy | Builds and fills the draft campaign |
| campaign-challenger | Benchmarks a pasted campaign and pasted history | Pulls your campaigns, stats and copy live, applies the fixes in place |
| reply-draft-assistant | Drafts the answer to a pasted thread | Reads your inbox and sends on your approval |
| objection-analyzer | Works on pasted threads | Reads the reply threads of your campaigns live |

### Connect the MCP

The La Growth Machine MCP is hosted (remote): there's nothing to run locally, and no API key to copy. On first use a browser tab opens to sign in to La Growth Machine (OAuth) — new accounts can be created from that tab. Once connected, Claude can act in your workspace: import audiences, read campaigns and stats, pull your inbox, and send replies.

**Claude Code** (and Cursor, Codex, Amp):

```bash
claude mcp add --scope user --transport http LaGrowthMachine \
  https://mcp.lagrowthmachine.com
```

**Manual config** (clients that read an MCP JSON config):

```json
{
  "mcpServers": {
    "LaGrowthMachine": {
      "type": "http",
      "url": "https://mcp.lagrowthmachine.com"
    }
  }
}
```

**Claude.ai (web):** Settings → Connectors → Add custom connector → `https://mcp.lagrowthmachine.com`

The one-line installer at the top sets this up for you automatically.

### Available tools

The MCP exposes your La Growth Machine workspace to Claude. The skills above orchestrate these tools into full workflows.

**Campaigns — read**

| Tool | What it does |
|---|---|
| `list_campaigns` | List and filter your campaigns by status or name |
| `get_campaign_stats` | Acceptance, reply and conversion rates for a campaign |
| `get_campaign_messages` | The message sequence of a campaign, with its editable source |
| `get_campaign_steps` | The steps of a campaign sequence — channel, order, whether a message is attached |

**Campaigns — build & edit**

| Tool | What it does |
|---|---|
| `create_campaign_with_sequence` | Build a draft campaign from scratch: steps, delays and conditions, never launched (Pro, Ultimate and trial) |
| `validate_campaign_sequence` | Check a sequence before the campaign is created |
| `get_campaign_sequence` | The full sequence of a campaign: steps, delays, conditions |
| `replace_campaign_sequence` | Replace the sequence of a draft campaign |
| `duplicate_campaign` | Copy a campaign into an editable draft, without launching it |
| `add_campaign_step_message` | Write the message, the invitation note or the call script of a campaign step |
| `edit_campaign_message` | Rewrite a campaign step's message |
| `rename_campaign` | Rename a campaign (the name must be unique) |
| `set_campaign_audience` | Assign or change the audience of a campaign that hasn't started yet |
| `set_campaign_language` / `set_campaign_identity` | Set the language or the sending identity of a draft campaign |
| `set_campaign_auto_enrich` | Turn auto-enrichment of a campaign's leads on or off |
| `set_campaign_out_of_office` | Turn out-of-office auto-rescheduling on or off |
| `set_campaign_crm_sync` | Turn HubSpot / Pipedrive sync on or off (campaign must be paused) |
| `set_campaign_skip_rules` | Turn the "skip already contacted" rule on or off |

**Audiences & leads**

| Tool | What it does |
|---|---|
| `list_audiences` | Every audience with id, name and lead count — how you resolve an audience id by name |
| `get_audience` | Details and import status of an audience |
| `get_audience_leads` | Leads in an audience, full record (contact, company, enrichment status, custom attributes) |
| `create_audience_from_url` | Build an audience from a LinkedIn / Sales Navigator search, a post's engagers or an event's attendees |
| `create_lead` | Create or update a lead and attach it to an audience |
| `enrich_lead` | Find a lead's pro email and/or refresh their LinkedIn fields — spends credits, confirms the cost first |
| `get_enrich_result` | Poll the result of an enrichment request |
| `get_credits` | Your credit balance — check it before enriching |

**Leads & conversations**

| Tool | What it does |
|---|---|
| `get_lead_conversations` | A lead's conversations across channels |
| `get_conversation_messages` | The full message thread of a conversation |
| `get_lead_logs` | Activity log for a lead (sent, accepted, replied…) |

**Inbox**

| Tool | What it does |
|---|---|
| `get_conversations_to_reply` | Conversations waiting on your reply |
| `get_unread_conversations` | Unread conversations |
| `get_favourite_conversations` | Starred conversations |
| `search_conversations` | Filter the whole inbox (campaign, channel, date, status…) |

**Send & manage**

| Tool | What it does |
|---|---|
| `send_message` | Send a message on LinkedIn (text or voice note) or by email (thread-aware replies): `channel` picks which |
| `snooze_conversation` / `unsnooze_conversation` | Snooze a conversation until later |
| `archive_conversation` / `unarchive_conversation` | Archive or restore a conversation |

**Account & workspace**

| Tool | What it does |
|---|---|
| `list_identities` | Your connected LinkedIn / email identities |
| `list_members` | The members of your LGM account |
| `list_workspaces` | The workspaces you can act in, when your account spans several |
| `save_identity_preference` | Save tone, language or style preferences for an identity's AI-generated content |

**Posts**

| Tool | What it does |
|---|---|
| `enrich_post` | Read a LinkedIn post's content and engagement from its URL |

**Analytics (BigQuery)**

| Tool | What it does |
|---|---|
| `ask_your_outbound` | Run a read-only SQL query over your outbound activity logs in BigQuery — funnels, reply times, per-step rates |
| `get_bigquery_logs_guide` | The logs schema, verified metric definitions and example queries — read it before querying |

**→ [Try La Growth Machine free](https://app.lagrowthmachine.com/register/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=github-gtm-skills-library-readme)**

---

## Get new skills as soon as they ship

A new outbound workflow drops every week — a skill, a playbook, or an MCP scenario. They all land on the [MCP Toolkit](https://lagrowthmachine.com/mcp-toolkit/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=drops-mcp-toolkit).

**→ [Subscribe](https://tally.so/r/NpRWgp)** to get each one the day it ships.

---

## License

MIT — see [LICENSE](LICENSE).

## Built by La Growth Machine

LGM is the multichannel outbound platform behind these skills. We use this exact toolkit internally.

[lagrowthmachine.com](https://app.lagrowthmachine.com/register/?utm_source=github&utm_medium=readme&utm_campaign=github-gtm-skills-library&utm_content=github-gtm-skills-library-readme)

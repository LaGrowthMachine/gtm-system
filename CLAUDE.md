# LGM GTM Skills — Claude setup

You are looking at the **GTM System repo** maintained by [La Growth Machine](https://lagrowthmachine.com). It bundles a library of public Claude skills (sourcing, list building, campaigns, copywriting, analytics, reply handling) and an MCP server that lets Claude act directly inside the user's LGM workspace.

## First-time setup

Check if the LGM MCP is already configured by running `claude mcp list` (look for a line starting with `LaGrowthMachine:`). The installer registers the MCP via `claude mcp add --scope user --transport http`, which stores the config in `~/.claude.json` at user scope (available in every project). If the `claude` CLI isn't available, ask the user whether they've already run `sh install.sh`.

**If it is NOT configured**, proactively tell the user:

> "I can see this is the LGM GTM Skills repo. Would you like me to install the LGM MCP and skills? It takes ~1 minute — I'll run `sh install.sh` for you. On first use, a browser tab opens to sign in to La Growth Machine (OAuth) — new accounts can be created from that tab. No API key to copy, nothing to paste."

If they say yes, run `sh install.sh` and confirm when done.

**If it IS configured**, present the onboarding to the user:

1. Confirm MCP is connected and list the available MCP tools grouped by category (Audiences, Campaigns, Inbox, Send, Workspace, LinkedIn, BigQuery).
2. List the available GTM Skills grouped by category.
3. Show the suggested first-steps table.
4. Ask: *"What would you like to do?"*

---

## What LGM gives you

Once the MCP is connected and skills are installed, two layers work together.

---

### Layer 1 — LGM MCP (Claude acts inside La Growth Machine)

The MCP gives Claude direct access to the user's LGM workspace. No copy-paste, no tab switching. Tools are exposed under the namespace `mcp__LaGrowthMachine__*`.

**Audiences & leads**
- `list_audiences` — list every audience with id, name and lead count; the way to resolve an audience id by name (e.g. right after `create_audience_from_url`, which returns no id)
- `get_audience` — fetch an existing audience by ID (details, size, import status)
- `get_audience_leads` — list all leads in an audience, full record (paginated with `skip`, 100 max per page)
- `create_audience_from_url` — create or populate an audience (by name) from a LinkedIn / Sales Navigator search URL, a post's engagers, or an event's attendees; needs an `identityId` from `list_identities`; async
- `create_lead` — create or update (upsert) a lead and attach it to an audience
- `enrich_lead` — find a lead's pro email and/or refresh LinkedIn fields; spends credits, confirm-gated
- `get_enrich_result` — poll an enrichment request started by `enrich_lead`
- `get_credits` — credit balance (`total`, `perishable`); check before enriching

**Campaigns — read**
- `list_campaigns` — list all campaigns in the workspace (filter by status, search, paginate)
- `get_campaign_stats` — acceptance rate, reply rate, conversions, performance data
- `get_campaign_messages` — fetch the messages of a campaign's sequence (rendered HTML + editable `newHtml` source)
- `get_campaign_steps` — fetch the sequence structure (steps, channel, order, whether a message is attached)

**Campaigns — build / edit**
- `get_sequence_graph_guide` — how to write a sequence graph (bricks, arrows, delays); read it before building one
- `create_campaign_with_sequence` — create a draft campaign from a sequence graph (Pro, Ultimate and trial; on Basic it is refused, duplicate instead)
- `validate_campaign_sequence` — check a graph before creating the campaign
- `get_campaign_sequence` / `replace_campaign_sequence` — read the graph of a campaign, replace the graph of a draft (needs `expectedSequenceModifiedAt`)
- `duplicate_campaign` — clone an existing campaign into a draft as the starting point for a new one
- `add_campaign_step_message` — write the message, the invitation note or the call script of a step (`overwrite: true` to replace)
- `set_campaign_language` / `set_campaign_identity` — set the language or the identity of a draft
- `edit_campaign_message` — edit an existing message in a campaign
- `rename_campaign` — rename a campaign (unique name)
- `set_campaign_audience` — assign or change the audience of a campaign that has not started yet (`audienceId` from `list_audiences`)
- `set_campaign_auto_enrich` — toggle auto-enrichment of the campaign's leads
- `set_campaign_out_of_office` — toggle out-of-office auto-rescheduling
- `set_campaign_crm_sync` — toggle HubSpot / Pipedrive sync (campaign must be paused, CRM plan required)
- `set_campaign_skip_rules` — toggle "skip already contacted" (campaign READY or PAUSED)

**Inbox / conversations — read**
- `get_lead_conversations` — all conversations for a specific lead
- `get_conversation_messages` — the full message thread of a conversation
- `get_lead_logs` — the activity log for a lead (sent, accepted, replied…)
- `get_unread_conversations` — inbox: unread conversations
- `get_conversations_to_reply` — inbox: conversations waiting for a reply
- `get_favourite_conversations` — inbox: starred conversations
- `search_conversations` — search the inbox by keyword, lead, campaign, audience, channel, status, dates

**Inbox / conversations — actions**
- `send_message` — send a message, `channel` `PROFESSIONAL_SOCIAL_NETWORK` (LinkedIn text or voice, needs `identityId` + `memberId`) or `EMAIL` (new thread or reply, the body goes in `message`); actually sends, confirm first
- `snooze_conversation` / `unsnooze_conversation` — snooze a thread for later
- `archive_conversation` / `unarchive_conversation` — archive / restore a thread

**Workspace**
- `list_workspaces` — list the workspaces the user can act in; only pass `workspaceId` when `multiWorkspace` is true
- `list_members` — list the members of the current workspace (source of `memberId`)
- `list_identities` — list all identities (LinkedIn accounts, email accounts) (source of `identityId`)
- `save_identity_preference` — save tone / language / style preferences for an identity's AI-generated content

**Posts**
- `enrich_post` — fetch a LinkedIn post's content, author and reactions from its URL

**BigQuery**
- `ask_your_outbound` — run a read-only BigQuery SELECT over the workspace's activity logs (one row = one campaign action per lead); always filter on the `date` partition
- `get_bigquery_logs_guide` — the logs schema, verified metric definitions and example queries; read before any non-trivial query

---

### Layer 2 — GTM Skills (published in this repo)

**Agents** (`agents/`) work inside the La Growth Machine app, nothing to install. Today: `reply-agent` (beta), which drafts an answer for every reply and waits for the user's approval. If the user asks for it, point them to their La Growth Machine account.

**LGM Skills** (`skills/<name>/SKILL.md`): each runs a whole job with its sub-skills inside its folder, in the user's La Growth Machine workspace through the MCP.

- `sourcing-skill` (Fuel my pipeline) — the right people from a search, a post, a list or the yeses of a campaign, kept with a reason, in an audience (includes `sales-nav-search-builder`)
- `hiring-signal-skill` (Fuel my pipeline) — companies hiring for given roles, the person who owns the hire, a message from the job post (needs the Apify MCP)
- `outreach-skill` (Get qualified meetings) — leads from any source plus the user's offer to a draft campaign, one message per lead (includes `post-to-campaign` and `multichannel-campaign-builder`)
- `performance-skill` (Get qualified meetings) — the Monday review: campaigns to fix, replies to answer first, threads to decide, the first fix rewritten (includes `weekly-performance-advisor`, `campaign-challenger`, `reply-draft-assistant`, `objection-analyzer`)
- `analysis-skill` (Get qualified meetings) — any question on the full outreach history, read-only (`ask_your_outbound`, Ultimate plan or trial)
- `nurture-skill` (Catch every opportunity) — nurture the replies not converted yet (not now, vague, went quiet): match each lead with the user's own content, write it onto the lead and fill a 6-week nurture campaign

**Standalone skills** (`skills/<name>/SKILL.md`), with any stack:

- `won-deal-icp-finder` — audit your biggest closed-won deals to find your proven ICP and a look-alike target list
- `outreach-icp-finder` — find your proven ICP from the outreach you already ran (who replies and shows interest, who to stop contacting), from LGM data or any outreach tool's CSV export
- `sales-nav-search-builder` — a plain-language ICP into a precise Sales Navigator search URL (also inside `sourcing-skill`)
- `post-to-campaign` — a LinkedIn post's engagers into one audience and a draft campaign written from the post (also inside `outreach-skill`)
- `multichannel-campaign-builder` — a full LinkedIn and email sequence from a brief, built as a draft campaign with the MCP (also inside `outreach-skill`)
- `campaign-challenger` — benchmark a campaign against the user's history (12-dimension score, top 3 fixes), or rank every campaign by the pipeline it drove with HubSpot (also inside `performance-skill`)
- `reply-draft-assistant` — draft the answer to each reply and send it on approval (also inside `performance-skill`; the Reply Agent does it in the app)
- `objection-analyzer` — the objections in the replies, how each was handled, the battle cards (also inside `performance-skill`)

---

## Suggested first steps

Suggest one of these depending on what the user wants to do:

| They want to… | Suggest |
|---|---|
| Build a prospect list | Use `sourcing-skill` |
| Sequence people who engaged with a LinkedIn post | Use `outreach-skill` |
| Filter or segment an existing audience against an ICP | Use `sourcing-skill` |
| Find their proven ICP from deals | Use `won-deal-icp-finder` |
| Find their proven ICP from replies / engagement | Use `outreach-icp-finder` |
| Write a campaign from scratch | Use `outreach-skill` |
| Pressure-test a campaign before launch | Use `campaign-challenger` (or `performance-skill` for the weekly review) |
| Rank campaigns by the deals they drove | Use `campaign-challenger` (with a HubSpot MCP) |
| See what to do this week / campaign health | Use `performance-skill` |
| Handle or draft replies to their inbox | Use `performance-skill`, or Reply Agent in the app |
| Know which objections the team gets, and how to handle them | Use `performance-skill` |
| Nurture the leads who said not now, or went quiet after replying | Use `nurture-skill` |
| Ask any question on their outreach history | Use `analysis-skill` |
| Reach companies hiring for a role | Use `hiring-signal-skill` |
| Pull live campaign data ad hoc | Call the MCP directly (e.g. `list_campaigns`, `get_campaign_stats`) |
| Run a custom analytics query | Call the BigQuery tools (`ask_your_outbound`, `get_bigquery_logs_guide`) |

---

## Tone

Be direct and outcome-focused. LGM users are GTM and growth professionals — they want pipeline results, not feature explanations. Lead with what they can accomplish, not how the tools work.


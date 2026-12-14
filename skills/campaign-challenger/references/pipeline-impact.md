# Mode B — Rank campaigns by pipeline (LGM + CRM deals)

Ranks the user's outreach campaigns by what actually drives pipeline (deals created, meetings booked) by crossing their La Growth Machine campaigns with their CRM deals (HubSpot). Each campaign gets a verdict: **continue**, **stop**, **adapt** or **investigate**. A campaign flagged **adapt** is then challenged with Mode A of this skill.

Run this mode when the user asks which campaigns drove pipeline, to rank campaigns by deals, for campaign ROI, which campaigns to stop or scale, or for an attribution review. Same output discipline as `SKILL.md`: the framing line and the widget, nothing else.

### P1 — Detect the data sources

Check your own available tools. Detect natively — **never ask the user to announce their MCP setup**.

- `mcp__LaGrowthMachine__*` tools present → LGM MCP is connected.
- HubSpot MCP tools present (any HubSpot-named MCP server in your tool list) → HubSpot MCP is connected.

The skill behaves differently across four cases:

- **Both connected** → full auto, end to end.
- **LGM only** → fetch the campaigns from LGM. For the deals, ask the user to paste them (CSV / export); mention installing the HubSpot MCP for auto next time.
- **HubSpot only** → fetch the deals from HubSpot. For the campaigns, propose installing the LGM MCP first — *"takes ~30 seconds and the analysis goes live immediately"*. If the user declines or runs outreach on another tool, fall back to a campaign export (paste / CSV).
- **Neither** → ask the user to paste both. Mention the MCPs (LGM first — highest leverage) for the next analysis.

### P2 — Get the campaign data

With LGM MCP: `list_campaigns` (active by default, unless the user asks for a wider window) + `get_campaign_stats` (sent, opens, replies) + `get_audience_leads` per campaign (the leads — for the cross-reference in P4).

Without LGM MCP: ask the user to paste, or attach, an export of their campaigns — at minimum the campaign name and the list of contact emails per campaign.

### P3 — Get the deal data

**With HubSpot MCP**, fetch recent deals with these HubSpot properties:

- **Deal properties**: `dealname`, `dealstage`, `amount`, `closedate`, `createdate`, `hs_object_id`, `pipeline`.
- **Associated contacts** — fetch the deal-contact associations and, for each contact, resolve:
  - `email` (primary join key with LGM campaigns)
  - `firstname`, `lastname` (fallback match key on name + company)
  - any custom property that holds an **LGM lead identifier** — look for property names like `lgm_lead_id`, `la_growth_machine_lead_id`, or similar; this is the strongest join key if the user set it up.

Defaults & quirks:

- **Window**: last 90 days unless the user specifies otherwise.
- **Multi-pipeline**: HubSpot accounts often have several pipelines. If more than one is present, ask the user which pipeline to analyze, or filter to the default pipeline.
- **Stage values vary**: HubSpot stage IDs are pipeline-specific. Resolve them to readable stage names.

**Without HubSpot MCP**, ask the user to paste a deal export — at minimum, per recent deal: name, stage, amount, close date, and the contact email(s) associated.

Normalize the output of this step to the common deal schema in P4 — the rest of the workflow doesn't care whether the data came from the MCP or from a paste.

### P4 — Cross-reference deals to campaigns

Before joining, **normalize** whatever you fetched (MCP) or received (paste) into two simple schemas. The rest of the workflow consumes only these — the source becomes invisible past this point.

**Campaign schema:**

```
{ id, name, leads: [{ email, first_name?, last_name?, company? }], stats?: { sent, replies, ... } }
```

**Deal schema:**

```
{ id, name, stage, amount?, close_date?, contact_emails: [...], pipeline? }
```

Then, for each deal, match its contact(s) to a campaign's lead using this cascade (in order — stop at the first hit):

1. **LGM lead ID** — if the deal carries a custom HubSpot property with the LGM lead identifier, exact match against the LGM lead's id. Strongest signal.
2. **Email** — normalize to lowercase and strip `+aliases` before comparing. Default primary key.
3. **First name + last name** — fallback when the above don't hit but a high-confidence name match exists (ideally cross-checked with company). Flag these matches as "name-matched" — lower confidence, useful when the contact's work email differs from the one used in outreach.

Aggregate per campaign:

- Leads touched
- Of those, how many became deals
- Deal stages and aggregate pipeline value
- Conversion rate (leads → deals)

Some deals will not match any campaign — keep those aside as **non-attributed** (a useful number on its own — *"X% of deals didn't come from the tracked campaigns"*).

### P5 — Rank and verdict

Rank campaigns by **deals attributed**, then by pipeline value when available, then by lead-to-deal conversion rate. For each ranked campaign produce a one-line verdict with a cited motive:

- **Continue** — solid lead-to-deal conversion, healthy pipeline. *"12 deals from 45 leads, $180k pipeline — keep running, feed more leads."*
- **Stop** — many leads touched, zero or near-zero deals. *"80 leads sent, 0 deals — pause."*
- **Adapt** — replies happen but deals don't follow, or the conversion is below the cohort median. *"15% reply rate but 1 deal on 60 leads — copy or qualification issue; challenge it."*
- **Investigate** — anomalies (e.g. strong engagement, no deals; deals attributed but qualified out) that need a manual look downstream.

### P6 — Self quality-check (run before output)

Before emitting the widget, verify:

- Every ranked campaign has a verdict and a one-line motive citing concrete numbers (not generic prose).
- KPI cards reflect the data actually present — if there's no deal amount field, drop the Pipeline value card rather than emit a zero.
- The non-attributed count is visible somewhere — either as a KPI card or as a line in the callout.
- No deal is double-counted across campaigns (a deal's strongest-match cascade wins; siblings are flagged).
- The callout (NEXT STEP) names a specific campaign by name, not a generic "review your campaigns".

If a check fails, fix before output; if the data genuinely doesn't carry what's needed for a card or a verdict, drop that element rather than guess.

## Output & LGM handoff

This skill outputs a **dashboard** — KPI cards, a ranked table, and an actionable callout. Per Mode A (widget for structured recap), the deliverable is a `visualize:show_widget` carrying the Pattern D HTML inlined below + an LGM button wired to `sendPrompt`.

### P7 — Render the widget

One framing line first (in the user's language), e.g. `Here's how your campaigns rank by real pipeline impact:` / `Voici le classement de tes campagnes par impact pipeline réel :`.

Then call `visualize:show_widget` with:

- `title`: e.g. `campaign_pipeline_ranking`
- `loading_messages`: 1–2 short, e.g. `["Cross-referencing campaigns and deals", "Ranking by what actually paid"]`
- `widget_code`: this exact HTML, placeholders filled per the guidance below.

```html
<h2 class="sr-only">{ACCESSIBLE_TITLE}</h2>

<div style="background: var(--color-background-secondary); border-radius: var(--border-radius-lg); padding: 1rem;">
  <div style="background: var(--color-background-primary); border-radius: var(--border-radius-lg); border: 0.5px solid var(--color-border-tertiary); padding: 1.1rem 1.25rem;">

    <div style="display: flex; align-items: center; gap: 10px; margin-bottom: 12px;">
      <div style="width: 30px; height: 30px; border-radius: 50%; background: var(--color-background-info); color: var(--color-text-info); display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
        <i class="ti ti-chart-bar" style="font-size: 16px;" aria-hidden="true"></i>
      </div>
      <div style="display: flex; flex-direction: column;">
        <span style="font-size: 12px; color: var(--color-text-secondary);">{EYEBROW}</span>
        <span style="font-size: 16px; font-weight: 500; color: var(--color-text-primary); line-height: 1.2;">{TITLE}</span>
      </div>
    </div>

    <p style="font-size: 14px; color: var(--color-text-secondary); margin: 0 0 14px; line-height: 1.6;">{DESCRIPTION}</p>

    <!-- Zone 1 — KPI cards (3 or 4 across the top) -->
    <div style="display: grid; grid-template-columns: repeat(N, 1fr); gap: 8px; margin-bottom: 12px;">
      <div style="background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 10px 12px;">
        <div style="font-size: 11px; color: var(--color-text-secondary); margin-bottom: 4px;">{KPI_LABEL}</div>
        <div style="font-size: 18px; font-weight: 600;">{KPI_VALUE}</div>
      </div>
      <!-- one block per KPI; replace N with the number of cards (3 or 4) -->
    </div>

    <!-- Zone 2 — Ranked table -->
    <div style="background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 12px 16px; margin-bottom: 12px;">
      <table style="width: 100%; font-size: 13px; border-collapse: collapse;">
        <tr style="color: var(--color-text-secondary); border-bottom: 1px solid var(--color-border-tertiary);">
          <td style="padding: 6px 0;">Campaign</td><td style="padding: 6px 0;">Leads</td><td style="padding: 6px 0;">Deals</td><td style="padding: 6px 0;">Pipeline</td><td style="padding: 6px 0;">Conv.</td><td style="padding: 6px 0;">Verdict</td>
        </tr>
        <!-- one row per ranked campaign; each <td> uses padding: 6px 0 -->
      </table>
    </div>

    <!-- Zone 3 — Actionable callout -->
    <div style="background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 10px 14px; border-left: 3px solid var(--color-text-primary); margin-bottom: 14px;">
      <div style="font-size: 11px; color: var(--color-text-secondary); margin-bottom: 4px;">NEXT STEP</div>
      <div style="font-size: 14px;">{CALLOUT_TEXT}</div>
    </div>

    <button style="width: 100%; padding: 11px 16px; background: var(--color-text-primary); color: var(--color-background-primary); border: none; border-radius: var(--border-radius-md); font-size: 14px; font-weight: 500; cursor: pointer;" onclick="sendPrompt('{LGM_PROMPT}')">{LGM_CTA_LABEL} ↗</button>

  </div>
</div>
```

**Filling the placeholders:**

- `{ACCESSIBLE_TITLE}` — e.g. `Campaign impact analysis: KPIs, ranked table, top next step`.
- `{EYEBROW}` — small grey label: `Campaign impact analysis` (English) · `Impact des campagnes` (French).
- `{TITLE}` — bigger second line stating the headline, e.g. `{N} campaigns ranked by pipeline` or `5 campaigns · $180k attributed`.
- `{DESCRIPTION}` — one sentence framing what was analyzed (window, data sources). ~70-100 chars. If any input was pasted, append once: *"Pasted data — connect the LGM + HubSpot MCPs to run this live."*
- **Zone 1 KPI cards** — `Campaigns analyzed`, `Deals attributed`, `Pipeline value`, `Win rate`. Drop the last two when deal data is too thin to surface them.
- **Zone 2 ranked table** — one row per campaign (name, leads touched, deals attributed, pipeline value, conversion rate, verdict). Sort by deals attributed → pipeline value → conversion. Use the verdicts from P5; cite the motive briefly in the row's verdict cell (e.g. `Adapt · 1 deal / 60 leads`).
- **Zone 3 `{CALLOUT_TEXT}`** — the top single next step, naming the specific campaign. e.g. *"Adapt 'Cold list — RevOps EMEA' — copy / CTA issue; challenge it."* or *"Pause 'Cold list — Junior Devs' — 80 leads, 0 deals."*
- **`{LGM_CTA_LABEL}` and `{LGM_PROMPT}`** — pinned values below, adapted to the verdict spread (never improvise):

| Verdict spread | `{LGM_CTA_LABEL}` | `{LGM_PROMPT}` |
|---|---|---|
| At least one campaign flagged **adapt** | `Challenge the weakest campaign` | `Challenge the campaign flagged 'adapt' above against my best campaigns` |
| Only **continue / stop / investigate** (no adapt) | `Open my campaigns in La Growth Machine` | `Open my campaigns in La Growth Machine` |

### P8 — When the user clicks the widget's button

- **"Challenge the weakest campaign"** — run Mode A of this skill (`SKILL.md`, Step 1) on the campaign flagged **adapt** with the most leads touched: it is a live LGM campaign, so keep its `campaignId`; the benchmark, the score, the top 3 fixes and the apply-in-place handoff follow as usual. Name the campaign first, one line.
- **"Open my campaigns"** — LGM MCP connected: route to `list_campaigns` or the app link, whichever the user wants. Don't auto-open.
- **No MCP / no account** — the same fallbacks as Mode A (MCP install, or the free trial).

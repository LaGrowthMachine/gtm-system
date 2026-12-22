# Creating the Campaign in La Growth Machine (MCP)

How to turn the approved sequence into a **draft campaign inside LGM** using the MCP. This runs only when the user asks to create the campaign (the widget CTA or "yes, set it up") and the LGM campaign tools are available. Nothing is ever launched: the campaign is left a draft (`READY`) for the user to review and start.

## Two ways to get the structure

1. **Create it from scratch (Pro and Ultimate).** `create_campaign_with_sequence` creates the campaign with its whole workflow in one call: steps, channels, delays and conditions.
2. **Duplicate a campaign (Basic and the trial).** Start from one of the user's campaigns or a catalog template: duplicate it with `duplicate_campaign` and fill it. If the creation call answers with a sentence about the plan, relay it as is and duplicate. A duplicated draft can still change shape with `replace_campaign_sequence` when the plan allows it.

Read `get_sequence_graph_guide` once before building or changing a graph: it gives the format, the bricks, their exits and the error codes.

## The flow

The sequence is already written and approved. Now place it in LGM.

### Step A — build the graph

1. **Pick a starting point.** The closest of the user's campaigns (`list_campaigns`, then `get_campaign_sequence` on 1 to 3 candidates), a catalog model (`list_public_campaigns`, then `get_public_campaign_sequence`), or nothing: build from the bricks. Reusing a shape the user already runs is the safest start.
2. **Write the graph from the approved outline.** One node per touch, in order. `START` is the start node; every new node and arrow gets a fresh uuid v4 as id and key. The usual bricks:
   - `PROFESSIONAL_SOCIAL_NETWORK_VISIT_PROFILE` (warm-up), `PROFESSIONAL_SOCIAL_NETWORK_ADD_CONTACT` (invitation; `invite: true` when it carries a note), `PROFESSIONAL_SOCIAL_NETWORK_DIRECT_MESSAGE`, `GOOGLE_SEND_EMAIL`, `MANUAL_TASK_CALL` (call task with a script), `LGM_ADD_DELAY` (a wait between two steps), `PROFESSIONAL_SOCIAL_NETWORK_ACCEPT_REQUEST` (split: already a connection?), `LGM_HAS_ATTRIBUTE` (split on an attribute, e.g. has a `proEmail`).
   - Arrows: `AND_THEN/AND_THEN` right after a step; `DURING_DELAY/PROFESSIONAL_SOCIAL_NETWORK_ON_ACCEPT_REQUEST` and `IF_AFTER_DELAY/PROFESSIONAL_SOCIAL_NETWORK_DENY_REQUEST` after an invitation; `IF_AFTER_DELAY/PROFESSIONAL_SOCIAL_NETWORK_HAS_NOT_REPLY` after a LinkedIn message; `IF_AFTER_DELAY/GOOGLE_NO_REPLY` after an email. Delays are in ms and last at least 1 day (86400000; 3 days = 259200000; 7 days = 604800000).
   - Not creatable through the MCP: A/B steps, voice messages, X (Twitter) steps, webhooks. If the outline needs one, say so and offer the closest creatable shape, or let the user add it in the app after creation.
3. **Validate** with `validate_campaign_sequence` (pass the `identityId` when known: the note and call rules depend on it). Fix every broken rule it lists, then validate again. A refused graph creates nothing.

### Step B — confirm, then create

1. **Show the whole sequence** to the user in the conversation: each step with its channel, its delay and its condition, and the message it will hold. Wait for the go. This is the one confirmation before the write.
2. **Confirm the settings** with the same go: the campaign name (unique in the workspace), the identity (`list_identities`), the language and the audience if it already exists (`list_audiences`).
3. `create_campaign_with_sequence(name, graph, identityId, language, audienceId?)`. The campaign is a draft (`READY`); nothing is sent.
   - `language` is the language of the gender variables, not a translation: the leads' language when it is english, french, spanish, german, italian or portuguese, english otherwise.

### Step C — write the contents

1. `get_campaign_steps(campaignId)` lists the message steps and their `stepId`. Call steps and invitations without a note are not listed: their `stepId` is their node id in the graph (`get_campaign_sequence`).
2. `add_campaign_step_message(campaignId, stepId, ...)` once per step:
   - a LinkedIn message or an email: `newHtml` (and `subjectNewHtml` for an email);
   - the **note of an invitation**: `newHtml` too, plain sentences, no link. The identity needs LinkedIn Premium or Sales Navigator; otherwise send the invitation without a note;
   - a **call step**: `script`, plain text, 1500 characters at most;
   - a voice recording is added in the LGM app.
3. A step that already has a content is replaced only with `overwrite: true`, after the user agreed.

### Step D — settings and report

- **Audience**: `set_campaign_audience` if it was not given at creation (a draft only; personalized messages written for leads outside the new audience are deleted).
- **Identity**: `set_campaign_identity` if it must change.
- **CRM sync**: `set_campaign_crm_sync` (HubSpot and/or Pipedrive) when the user wants it and the account has it.
- **Report** one line per step (created / filled / skipped / error) and end with: the campaign is a **draft in LGM, not launched**; the user reviews and starts it. Link: [open it in La Growth Machine](https://app.lagrowthmachine.com/campaigns?utm_source=claude_skill&utm_medium=mcp&utm_campaign=post-to-campaign). `launch_campaign` refuses a campaign while a step has no content, and the skill never calls it.

## The fallback: duplicate and fill

On Basic and during the trial, or when the user wants to start from a campaign as is:

1. **Find a structural match.** `list_campaigns`; for a few candidates `get_campaign_steps`, and compare with the sequence (same channel mix, similar step count and order). Propose the 1 to 3 closest and let the **user confirm**. If none fits, fall back on the catalog (`list_public_campaigns`).
2. `duplicate_campaign(campaignId)` makes a draft copy (a number is added to its name: rename it with `rename_campaign`). Work on the copy.
3. **Check what came with the copy** with `get_campaign`. A copy of one of the user's campaigns keeps the audience, identity, language and CRM sync of its source; a copy of a catalog template has no audience, may come with a disconnected identity, the language French and the CRM sync on. Set them with `set_campaign_audience`, `set_campaign_identity`, `set_campaign_language` and `set_campaign_crm_sync`, with the user's agreement.
4. **Reconcile** the real steps with the sequence. On a 1:1 match, fill. On a mismatch, say what differs and offer: change the shape with `replace_campaign_sequence` (read `get_campaign_sequence` first and pass its `sequence.modifiedAt` as `expectedSequenceModifiedAt`; validate with `validate_campaign_sequence` and the `campaignId`), fit the strongest touches into the steps that exist, or let the user change it in the app. **Never silently cram** messages into the wrong steps or drop a touch without saying it.
5. **Fill each step**: an empty step with `add_campaign_step_message`, a step that has a message with `edit_campaign_message(campaignId, templateId, newHtml, subjectNewHtml?)` (`templateId` from `get_campaign_steps`).

## The `newHtml` format (this is what the tools accept)

Campaign messages are **not** plain text. Convert the approved copy to LGM `newHtml` before writing:

- Body is a sequence of block tags: `<p>…</p>`, `<ul><li>…</li></ul>`, `<h2>…</h2>`. Wrap all text in blocks.
- **One single line, no whitespace between top-level blocks**: `</p><p>`, never `</p> <p>`. Use `<p/>` for an empty spacer line.
- **Variables only as `<var name="firstname"/>`** (optional `default="there"`). **Never** `{{...}}`, `{...}`, `%...%` or `[...]`. The base copy uses `{{firstname}}` style: translate every one to a `<var>`.
- Allowed names: `firstname`, `lastname`, `companyName`, `companyUrl`, `jobTitle`, `location`, `industry`, `gender`, `longGender`, `proEmail`, `persoEmail`, `phone`, `customAttribute1`…`N` (or the label the workspace gave the attribute), and `identity.firstname`, `identity.companyName`, etc. `company` is **not** a variable: use `companyName`. An unknown name is refused.
- Inline tags: `<b> <i> <u> <s>`, `<br/>` (line break inside a paragraph), `<a href="https://..." track="true">text</a>`, `<spin>Hi|Hello</spin>` (text only), `<signature/>` (emails only).
- Escape `<` as `&lt;` and `&` as `&amp;`.
- **Email subject** (`subjectNewHtml`): a single `<p>…</p>` with text / `<var/>` / `<spin>` only, no lists, headings, images or signature. An email needs a subject, except a follow-up sent in the same thread.

Example email body (one line):
`<p>Hi <var name="firstname" default="there"/>,</p><p/><p>Noticed your work at <var name="companyName"/>. <a href="https://cal.com/me" track="true">Grab a slot</a>?</p><signature/>`

The server **validates and rejects malformed `newHtml`**: if a write is rejected, fix the format and retry; don't force it.

### Getting the variable names right

The rule is **verbatim**: `<var name="X"/>` uses the exact token from `{{X}}`. `{{firstname}}` → `<var name="firstname"/>`, `{{companyName}}` → `<var name="companyName"/>`, `{{customAttribute2}}` → `<var name="customAttribute2"/>` (custom attributes are lowercase `customAttribute`, not `CustomAttribute`). Do not rename or shorten the token. A personalised step in custom attributes holds only its attribute with the fallback version as default: `<p><var name="customAttribute2" default="the fallback message"/></p>`. In lead versions it holds the fallback text itself, and each lead's version is written over it later.

When you fill a duplicated campaign, call `get_campaign_messages` first: its `newHtml` shows the exact `<var name="…"/>` tokens already valid in this account. Mirror them.

## Fallback without the campaign tools

If the LGM MCP is not connected, or the campaign tools aren't available, do not attempt any of this: deliver the sequence as copyable code blocks (each step with its channel, its delay and its condition) and use the manual handoff (set it up in the LGM app). See the manual handoff of the skill this file belongs to.

## Deeper copy generation

For the sequence copy itself (angles, CTA progression, per-channel rules), the base rules live in `references/copywriting-rules.md`. If the `multichannel-campaign-builder` skill is installed, defer copy generation to it for a sharper result, then convert its output to `newHtml` here.

---
name: build-campaign
description: "Shared sub-skill. Builds the campaign in La Growth Machine from the approved outline (created from scratch on Pro and Ultimate, or duplicated from the user's campaigns or the catalog on Basic and during the trial), fills its steps with the approved outline and writes the campaign file. Never launches."
---

# Build the campaign

The copy comes first. This skill takes the approved outline, finds the structure that fits it best, adapts where
needed with the human, then fills it. The campaign always stays a draft.

## Two ways to get the structure, in this order

1. **Create it.** On the Pro and Ultimate plans, `create_campaign_with_sequence` builds the campaign from the outline
   in one call: its steps, channels, delays and conditions.
2. **Duplicate it.** On the Basic plan and during the trial, start from a campaign: duplicate one of the user's
   campaigns or a catalog template and fill it. If the creation call answers with a sentence about the plan, relay it
   as is and duplicate.

When neither works (no campaign tools): write the structure for the user to set up in the app (each step with its
channel, its delay in days, its condition such as "if not connected" or "if no reply", and the message it holds),
then fill it once they give its name.

The mechanics (graph format, bricks, `newHtml`) are in `references/lgm-campaign-create.md`.

## Part 1. Build the structure

Input: the approved outline (its channels, its number of touches, their order, the waits between them).

1. **Start from what the user already runs.** Call `list_campaigns`. For the plausible candidates, read the workflow
   with `get_campaign_sequence` and compare: same channels, a step count and an order close to the outline. Prefer a
   campaign whose messages already use custom attributes: it was built for per-lead copy. In the lead versions
   output, each step then holds the fallback text of its message instead of its attribute. A new user starts from a
   catalog model (`list_public_campaigns`, then `get_public_campaign_sequence`):

   | Channel mix | Catalog model |
   |---|---|
   | LinkedIn + email | "Linkedin > Email \| 3 follow-ups" |
   | Email only | "Email Only - 4 Follow-ups" |
   | LinkedIn only | "LinkedIn Only - 3 Follow-ups" |

2. **Write the graph from the outline**, using that shape as a base: one node per touch, the waits as delays, the
   conditions as arrows ("if not connected after 7 days", "if no reply after 3 days"). Read `get_sequence_graph_guide`
   once for the bricks and their exits. A/B steps, voice messages, X steps and webhooks cannot be created: say so and
   offer the closest shape.
3. **Validate** with `validate_campaign_sequence` (with the `identityId`: an invitation with a note needs LinkedIn
   Premium or Sales Navigator). Fix what it lists.
4. **Show the whole sequence** to the human, each step with its channel, its delay, its condition and its message, with
   the campaign name, the identity (`list_identities`) and the language (the leads' language for the gender
   variables). Never create without their yes.
5. **Create** with `create_campaign_with_sequence`. The campaign is a draft (READY). The audience is attached at the
   push (`set_campaign_audience`).
6. **The CRM sync**, if the human wants it: `set_campaign_crm_sync`.

**On Basic and during the trial**, duplicate instead:

1. Propose the 1 to 3 closest campaigns (or the catalog model), each with its shape in one line and what differs from
   the outline. Let the user confirm. Never pick alone.
2. **Duplicate** it with `duplicate_campaign` and work on the copy. A catalog template can only be read after it is
   duplicated.
3. **Check what came with the copy** with `get_campaign`: identity, language, CRM sync, audience.
   - A copy of one of the user's campaigns keeps the audience, identity, language and CRM sync of its source.
   - A copy of a **catalog template** has **no audience**, may come with a disconnected identity, the language French
     and the CRM sync on.
   Set them with the human's agreement: `set_campaign_identity`, `set_campaign_language`, `set_campaign_crm_sync`.
4. **Reconcile** the shape with the outline. If it differs and the plan allows it, change it with
   `replace_campaign_sequence` (draft only; read `get_campaign_sequence` first and pass its `modifiedAt`).

## Part 2. Adapt and fill

1. **Reconcile.** Compare the steps of the campaign (`get_campaign_steps`) with the outline. If they match one to one,
   go on. If they do not (a duplicate that could not be reshaped), say what differs and offer the options: fit the
   strongest touches into the steps that exist, ask the agent's writing step for the missing messages
   (the step that wrote the sequence, or the outline for a hiring campaign) or let the user change the structure in the app. Never
   cram messages into the wrong steps. Never drop a touch without saying it.
2. **Confirm before the first write** if the sequence was not already shown with its messages: it changes the user's
   workspace.
3. **Fill each step**, in the `newHtml` format described in `references/lgm-campaign-create.md`:
   - an empty step: `add_campaign_step_message`;
   - the **note of an invitation**: `add_campaign_step_message` too (its `stepId` is the node id of the graph when
     `get_campaign_steps` does not list it);
   - a **call step**: `add_campaign_step_message` with `script` (plain text, 1500 characters at most);
   - a step that has a message (a duplicate): `edit_campaign_message`.
4. **Fill each step according to the mode** of the outline:
   - **Personalised, in lead versions** (the default output of the agent, on a draft): the step holds the fallback
     text of its message, `<var name="firstname"/>` as the only variable. Each lead's own message is written later
     as its lead version (`write-lead-messages`), over this shared text.
   - **Personalised, in custom attributes** (Basic, a campaign that runs, or steps that already hold attributes):
     the step holds only its attribute, `<p><var name="customAttribute2"/></p>`. Give it the fallback version as
     default: `<var name="customAttribute2" default="the fallback message"/>` (accepted by the MCP, checked
     2026-11-25), so a lead with no value still gets a full message. An email whose subject changes per lead gets
     its subject attribute the same way in `subjectNewHtml`.
   The calling agent says which output it chose. When it says nothing, ask: never guess the output.
   - **Template**: the final text of the outline, with `<var name="firstname"/>` as the only variable.
   When the copy already has messages, mirror the variable names it uses (`get_campaign_messages`). A catalog copy
   has none: use the names above.
5. **Rename** a duplicated copy with the campaign name (`rename_campaign`).
6. **Write the campaign file** from `references/campaign-file-template.md`: objective, target, signal, structure
   used, campaign id, audience name, the mode, the outline and the attribute table. When the client can write files, save it as
   `campaigns/<campaign-slug>.md` in the user's project folder; otherwise give it as one block for the user to keep.
   It holds no lead data.
7. **Report** one line per step (filled, skipped, error). End with: the campaign is a draft, not launched.

## Rules

- Never launch or resume a campaign.
- Voice steps are left as they are: the recording is added in the app.
- If a write is rejected, fix the format and retry. Do not force it.

## To verify on a real account

- The real steps of the three catalog templates.
- A first campaign created end to end with `create_campaign_with_sequence` (graph, note, call script).
- How a message written with a custom attribute variable renders for a lead (the variable itself is accepted).

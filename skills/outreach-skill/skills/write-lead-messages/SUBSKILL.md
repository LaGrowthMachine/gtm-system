---
name: write-lead-messages
description: "Shared sub-skill. Writes approved messages into a La Growth Machine campaign as lead versions (one lead, one step, sent instead of the shared message), 100 per call, reports every refusal with its reason, switches to custom attributes when the plan has no lead versions (Basic), reads back and deletes a version on request. Writes only texts the user approved. Never launches."
---

# Write the lead versions

A lead version is the whole message of one step for one lead. When the step runs for this lead, La Growth Machine
sends the version instead of the shared message. A lead with no version gets the shared message: nothing is ever
empty. Versions cost no credit.

## Input

- The campaign id.
- The approved table: for each row, the `stepId`, the `leadId`, the body and, on an email step, the subject.
- Whether the campaign is a draft or running (from `get_campaign`).

## Steps

1. **Check the table** before any call.
   - Each body is in `newHtml` (format below), each subject a single `<p>…</p>`.
   - No subject on a step with `sameThread: true`.
   - No step of type A/B, voice, call or an invitation without a note.
   - The same lead appears once per step.
   - Each lead is in the audience of the campaign.
   
   A row that fails is left out and named.

   Then count the rows of the call and compare them with the number the user approved (leads × steps of the table).
   Build the rows from the approved table, never from a count kept in mind. When the two numbers differ, stop and
   say which rows are missing or extra before any call.
2. **Running campaign**: say "these N versions go out at the next step of each lead" and wait for the yes, unless
   the yes was given on the table that named it.
3. **Write** with `write_lead_messages`, one campaign per call, 100 rows at most per call. Above 100, split in several
   calls. The limit is 120 calls per minute per workspace: the tool waits once when the delay is short.
4. **Read the result row by row.** A call that succeeds can still refuse rows. Never assume every row was written.
   Note each refused row with its reason (table below).
5. **The whole call is refused**:
   - Because the workspace does not have the feature: go to "On Basic: custom attributes". Ask before switching.
   - Because the campaign is stopped: stop, say so.
   - Because the input is invalid (an error 400 that names the row, for example `"messages[1]" contains a duplicate value` when the same lead is twice on one step): fix the row named and call again once.
6. **Read back** a sample: `list_lead_messages` on each step written (`status` TO_SEND), then `get_lead_message` on
   2 or 3 leads to compare the text with the approved one.
7. **Recap**: per step, written, refused with the reason, leads who keep the shared message. End with what to check
   in the app (below). Nothing was launched.

## The refusals and what to say

| Refusal | What it means | What to do |
|---|---|---|
| The lead already received the step | The step is past for this lead | Nothing. Say it. Personalise a later step if the user wants |
| A task waits in the inbox for this lead and step | A manual step is pending | Nothing. The user handles the task |
| The lead is not in the audience or out of the sequence (replied, stopped, finished). Seen: "This lead is not part of this campaign." | The version would never be sent | Nothing. A lead who replied belongs to the inbox |
| The campaign is stopped | No step will run | Stop |
| A/B step or a type the feature does not cover | Not supported | Leave the step |
| The note is too long. Seen: "This note is 326 characters long for this lead; this identity allows 300." | Over the limit of the identity once the variables are filled (300 on a Sales Navigator identity). Our own rule stays 200 | Rewrite under 200 characters, show it, write again |
| A subject on a non-email step or on a same-thread follow-up. Seen: "A subject is only for email steps." | Not allowed | Drop the subject, write again |

## The `newHtml` format

The same as `edit_campaign_message` (`{SKILL_BASE}/skills/build-campaign/references/lgm-campaign-create.md`):

- Block tags only, on one single line, no space between blocks: `<p>…</p><p>…</p>`. `<p/>` for an empty line.
- `<br/>` for a line break inside a paragraph.
- Variables as `<var name="firstname"/>`, with the exact token the account uses (read `get_campaign_messages` and
  mirror its tokens).
- `<signature/>` at the end of an email body, when the shared message has one.
- The subject: a single `<p>…</p>` with text and variables only.

Example of a LinkedIn message:
`<p>Hi <var name="firstname"/>,</p><p/><p>First sentence.</p><p>Second sentence and the question?</p>`

## On Basic: custom attributes

When the workspace has no lead versions, the same texts go through custom attributes. Say it first and wait for the
yes: it changes the shared message of the step.

1. **Pick one free custom attribute per step.** A free attribute is empty on the leads of this campaign and has no
   label in the workspace. A label means another campaign uses it.
2. **Leave out the leads that are in another campaign**: their attribute would be overwritten there. Count them.
3. **Change the shared message of the step** to hold only the attribute, with the current shared text as the
   default: `<p><var name="customAttribute3" default="the current shared text"/></p>` (`edit_campaign_message`).
   Every lead with no value keeps the current message. On a running campaign, say that the step changes for every
   lead who has not received it.
4. **Write the values on the leads already in the audience.** Not with `push-leads`: it skips a lead already in the
   audience, so the value would never be written. For each lead, call `create_lead` with its `leadId`, the audience
   name read from `get_campaign`, every custom attribute the lead already has (read with `get_audience_leads`,
   `include: ["customAttributes"]`) and the new value. With its `leadId` the lead is merged and its custom
   attributes are replaced (`{SKILL_BASE}/skills/push-leads/references/lgm-mcp-facts.md`, 2026-11-17): sending the old values too keeps them. Write one
   lead first, read it back, then the others.
5. **Read back** with `get_audience_leads` (`include: ["customAttributes"]`) and preview one lead in the app.

Per-lead subjects follow the same way through `subjectNewHtml`, except on a same-thread follow-up.

To test before relying on it: a default text with several paragraphs and line breaks inside an attribute.

## Delete

`delete_lead_message` removes the version of one lead on one step. The lead gets the shared message again. Only a
version still TO_SEND can be deleted. Before each delete, show the lead, the step and the text of the version
(`get_lead_message`), then wait for a yes. Naming the lead is not a yes. To change the text instead, write the
row again: the new text replaces the old one.

## What to check in the app

- The counter "N personalized" on each step written.
- The preview of one lead with a version and the "Personalized" filter of the preview.
- "See shared message" to compare.
- To approve every message before it goes out: the manual check of the campaign (the task is pre-filled with the
  version).

## Never

- Never write a text the user did not approve.
- Never call `launch_campaign` or `resume_campaign`.
- Never write lead names, emails or messages into a file.

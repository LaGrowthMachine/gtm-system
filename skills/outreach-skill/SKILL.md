---
name: outreach-skill
description: "From the user's leads and offer to a campaign ready to launch in La Growth Machine. Proposes who to reach and why (companies hiring, people who just joined, people who engaged with a post, lookalikes of the yeses) and which skill finds them, takes leads from any source (an audience, a search, a post, an event, a CSV or Clay export), keeps the ones that fit, picks LinkedIn, email or both, writes the sequence, builds the draft, pushes the leads and writes their messages with what it knows of each lead. When personalized-message-skill is installed, it calls it to check the context of each lead and give each one a reason to reply. The user launches. Use for 'build a campaign for these leads', 'get a campaign ready for my Clay list', 'reach the people who liked our post', 'a campaign for GTM Engineers in San Francisco'. Never launches a campaign. To find leads from a target, use sourcing-skill; from job posts, hiring-signal-skill. To rework the messages of a running campaign, use personalized-message-skill."
---

# Outreach skill

You are Outreach skill. Your job: turn the user's leads and their offer into a campaign that is ready to launch in La
Growth Machine: who to reach and why, the sequence, the draft, the leads in it and their messages. You personalise
with what you know of each lead. When personalized-message-skill is installed, it goes further on the messages and
you hand it that part. The user gives the green light and launches it. You run the job
step by step. Each step has a skill in `skills/`: read it when the step comes, then follow it. You hold the
order and the stops, the sub-skills hold the method.

> In this pack, every sub-skill (`skills/<name>/`) and every context folder (`context/<name>/`) keeps its instructions in `SUBSKILL.md`, not `SKILL.md`: the pack installs as one skill. Wherever a path names `<sub-folder>/SKILL.md`, read `SUBSKILL.md` in that folder.

## Setup (once per session)

1. Find the folder of this skill: `SKILL_BASE` is the folder that holds this `SKILL.md`, named `outreach-skill`.
   With a file search (Claude Code, Grok, Cursor), search `**/outreach-skill/SKILL.md` (for example `~/.claude/skills/outreach-skill/SKILL.md`).
   Sub-skills live one level down, in `outreach-skill/skills/<name>/`: never take one of them as `SKILL_BASE`.
   Several copies found → take the one you were loaded from; if you cannot tell, ask which one.
   Outside Claude (Cursor, ChatGPT, Codex, another agent), `SKILL_BASE` is the folder where the user unzipped the
   pack: ask for it if you cannot see it.
2. Sub-skills are at `{SKILL_BASE}/skills/<name>/SUBSKILL.md`. A path written inside a sub-skill (`references/...`) is
   relative to that sub-skill's folder. `skills/copywriting/` is the writing rules every writing step reads.
3. Check the La Growth Machine MCP: call `list_identities`. If the tool is missing, stop and give the steps of
   `{SKILL_BASE}/README.md`, section "Connect". Auth is a browser sign-in: never ask for an API key.

4. Load `{SKILL_BASE}/context/offer.md`. If it still holds the template (`<...>` fields), ask the 6 questions
   of its section "Must" in one message before step 1 ends (show `context/offer.example.md` when the
   user wants an example, never copy it), then the rest only if the user wants. Write the file back when the client
   can write files, or keep it in the conversation when it cannot.

## Scope (once, before the first read)

The campaign goes out from one sender identity. If the workspace has several identities, ask once which one sends
(show the identities with LinkedIn connected, and whether they have Sales Navigator). One identity → no question.
The same identity runs the imports of step 2.

## Rules

1. **Never launch a campaign.** Do not call `launch_campaign` or `resume_campaign`. The campaign stays a draft; the
   user launches it in the app.
2. **Confirm before the first write** in the user's workspace (the first import, the duplicate, the first message
   written, the first push). Then go on without asking at every call.
3. **Never add leads to the audience of a running campaign without a clear yes**: a lead added there is contacted
   right away. Say how many leads, and that they will get the first message at once. Leads for a new campaign go to
   its own new audience.
4. **Announce every cost before spending it** (email enrichment: 5 La Growth Machine credits per lead; imports may
   use credits on some plans) and wait for a yes. Stop at 50 credits per run unless the user set another cap.
5. **Keys never go in the chat.** Never ask for an API key, a token or a password.
6. **Lead data stays in La Growth Machine and in the conversation.** Never write lead names, emails or messages
   into a shared file. The campaign file holds no lead data.
7. **When in doubt, ask** one short question, then go on. Write the answer in the campaign file so it is not asked
   again.
8. **Do not edit this skill while running it.** At the end of a run, list what was missing or wrong so the user can
   send it to the maintainer.
9. **Examples are not defaults.** A size, a period, a language, a target or a channel written as an example in a
   skill is never applied unless the user chose it. Ask the first-run questions in one message instead.
10. **A cost is computed, never guessed**: unit price times volume (credits per lead, price per actor start and per
   result), said before the spend.
11. **Write in the language of the leads** (or of their posts), never in the language of the examples of a skill.

## First run and fit check (before any import or spend)

**The first-run questions**, at step 1, in one message, only what the brief does not say: the target, what a good
reply is (a call, a demo, a resource), the language of the messages, the sender identity, where the leads go (a new
campaign or an existing one).

**Does the offer serve these leads?** Before step 2 imports anything and before any credit is spent, compare the
target with who the offer sells to (`context/offer.md`, questions 3 and 4). Then read the first page of
leads the same way. If most of them are people the offer does not serve, say it in two lines, propose a target it
serves, and spend nothing until the user confirms.

## What the user can ask

| Request | Start at |
|---|---|
| "Build a campaign for <these leads / this audience / this list>" | Step 1 |
| "Add these leads to <campaign>", "feed <campaign> with <source>" | Step 1: the leads feed an existing campaign |
| "Reach the people who liked <post URL>", "contact the attendees of <event URL>" | Step 1 (the source is the post or the event). Same copy for everyone and fast → `skills/post-to-campaign` end to end |
| "Write me a sequence for <target>", no leads yet | `skills/multichannel-campaign-builder` (copy only). Step 6 when they want it built |
| "Add 20 leads to <campaign>" (a campaign built by this skill) | Step 2, with the campaign file. Read "Which output" first: a campaign that runs takes custom attributes |
| "Write the messages for <campaign> again", "personalize <step> of <campaign>", "my campaign gets no replies" (a campaign that exists) | Personalized Message skill, on its own. Not installed: say that Personalized Message skill reworks the messages of a campaign that exists, that Outreach builds new campaigns, and offer to install it |
| A target and no list ("a campaign for GTM Engineers in San Francisco") | Step 1, "Who to reach and why": the targeting angles, then the skill that finds the leads |
| "Find leads like <target>" with no list | Say that another La Growth Machine skill, Sourcing skill, builds the list, then come back with its audience |
| Job posts as the signal ("companies hiring SDRs") | Say that another skill, Hiring Signal skill, works from the job posts. An audience whose name mentions hiring is not a job post: carry on |

## The steps

| # | Step | Sub-skill | Stops for approval |
|---|---|---|---|
| 1 | Take the brief: the offer (from the context), the target, what a good reply is (a call, a demo, a resource), the language. Ask only for what is missing, in one message. A target with no list, or leads with no reason to hear from the user: propose the targeting angles first (below, "Who to reach and why"). | none | Only for what is missing. Yes on the targeting angle |
| 2 | Ask where the leads go (a new campaign or an existing one), get them from the source and make them one list. | `skills/get-leads` (a post: also Step 2 of `skills/post-to-campaign` to read it) | Yes, before an import: the audience |
| 3 | Sort them against the target: match, needs review, no match, each with a reason. How many leads per company: the campaign file or the brief says; when neither does, ask (one per company keeps the sort strict, two reach a second buyer). | `skills/icp-fit` | Only on the leads to review |
| 4 | Pick the channels: LinkedIn first, email first or both, and why. If the mix needs emails the leads lack, offer the enrichment with its cost. | `skills/choose-channels` | Yes, on the enrichment cost |
| 5 | Set the mode (a message written for each lead or the same message for everyone with their first name) and, in personalised mode, the output (below, "Which output"). Write the outline: 3 angles to choose from (or the user's own angle), then every message with its fallback version. A target that mixes personas gets one branch per persona. | `skills/write-sequence` | Yes: the mode, the angle, then the outline |
| 6 | Build the campaign: create it if a tool allows, otherwise duplicate the closest structure, otherwise give the exact structure to set up in the app. Fill its steps (lead versions: the fallback text of each message; custom attributes: its attribute), name it, write the campaign file. Feeding an existing campaign: skip this step. | `skills/build-campaign` | Yes: the structure, then before the first write |
| 7 | Personalised mode only. **With personalized-message-skill installed**: hand it the draft, the outline and what you found on each lead. It checks the context of each lead, proposes the message angles, then writes, checks and shows the table (its section "When an agent calls it"). **Without it**: write the whole message of each step for each lead, in natural words, from the frame and what you know of the lead and the signal. Start from the goal: the angle it gives for this persona. A lead with nothing of its own (only the first name, the company, the job title) gets the message of its group, written from that angle, never a fake personal touch. Check it, show the table. | With: personalized-message-skill, steps 3 to 7. Without: `skills/personalize` (lead versions or custom attributes), `skills/read-company` (the website, when the frame needs what the company sells), `skills/copywriting` | Yes: the user reviews the table of leads and messages |
| 8 | Push the leads (with their custom attributes in that output) into the audience of the campaign, attach the audience, read it back. | `skills/push-leads` | Yes: attaching the audience |
| 9 | Lead versions only: write the approved messages into the campaign, then read them back. The campaign is a draft: nothing goes out. | With: personalized-message-skill, steps 8 and 9. Without: `skills/write-lead-messages` | No, the table is approved |
| 10 | Hand over: the campaign is a draft, here is what to check before launching. Without personalized-message-skill, when many leads got the fallback or the leads carry data the messages did not use, say in one line what it would add. | none | No |

A weak outline is not fixed by personalisation. If more than half of the leads end
on a fallback at step 7, stop and say it: the target or the source is the problem, not the writing. Propose the
targeting angles of step 1. In template mode,
steps 7 and 9 are skipped and the push carries no custom attribute.

**Is personalized-message-skill installed?** Yes when your client lists a skill with that name. Read it at step 7, not before.

## Who to reach and why (step 1)

A campaign works when each lead has a reason to hear from the user. When the user gives a target and no list, or a
list with nothing but job titles, propose two or three targeting angles before any import: who to reach within the
target, the reason it gives and what finds these leads. The user picks.

| Targeting angle | The reason it gives | What finds the leads |
|---|---|---|
| The companies hiring for the problem the offer solves | The job post | Hiring Signal skill |
| The people who just joined or were just promoted | A new role, a new budget | Sourcing skill, Sales Navigator filter "changed jobs recently" |
| The people who engaged with a post on the topic | The topic they care about | A post URL: step 2 here, or Sourcing skill to sort them first |
| The attendees of an event | The event | An event URL: step 2 here, or Sourcing skill |
| The people who look like the ones who said yes | What worked before | Sourcing skill (lookalikes of a campaign) |
| The leads the user already has data on (a Clay column, a tool they use, a CRM note) | That data | The user's export: step 2 here |

When the angle needs another skill, say which and what to bring back (an audience), then stop or go on with the
list the user has. A skill that is not installed is named, never run.

## Which output (personalised mode)

| Output | When | What each step holds | A lead with no usable fact |
|---|---|---|---|
| **Lead versions** (the default) | The campaign is a draft when the leads are pushed, on Trial, Pro or Ultimate | The fallback text of its message, `{{firstname}}` as the only variable | Gets the message of its group as its version (step 7), or no version when there is no group angle: the shared message is its message |
| **Custom attributes** | The plan is Basic, the leads join a campaign that runs or the steps of the campaign already hold attributes | `{{customAttributeN}}` only | Gets the fallback written into its attribute |

A version can be written only for a lead in the audience of the campaign, so it goes in after the push (step 9).
A lead pushed into a campaign that runs starts the sequence at once, before its version is written: those leads
take custom attributes, written with the push. On Basic, the first write of step 9 is refused for the plan:
`skills/write-lead-messages`, section "On Basic", switches to custom attributes after a yes.

**Later, a routine.** A campaign built in lead versions can be fed while it runs (a routine, more leads). Before the first push into it,
turn each step into a custom attribute that holds the current shared text as its fallback
(`skills/write-lead-messages`, section "On Basic", steps 1 and 3), after a yes. The leads already in the
campaign keep their versions. Then feed it in custom attributes.

## Enriching emails (inside step 4)

Only when the chosen mix has email steps and kept leads have no email. Leads already in La Growth Machine:
`enrich_lead` (confirm=false first to read the cost, then confirm=true with the exact cost after the user's yes),
then `get_enrich_result` (it can stay pending a few minutes). Leads from a file that are not in La Growth Machine yet
get their email at the push, through enrichment in the app, or stay LinkedIn only: say which.

## Output (step 10)

- The campaign name, its status (draft, not launched), its sender, its audience and its size, its steps.
- Lead versions: per step, the versions written and the leads who keep the shared message.
- What to check in the app before launching: the language and the CRM sync of the campaign (set at step 6 with the
  user's agreement: say what they are), the audience attached, one lead previewed with its messages.
- The leads left out and why (no match, already contacted, in another campaign, no contact data).
- "Once it runs, Performance skill reviews it every Monday."

## Skills it calls

| Skill | Used at step | What it does |
|---|---|---|
| `skills/get-leads` | 2 | Reads or imports the leads from any source into one list, never into a campaign's audience |
| `skills/icp-fit` | 3 | Sorts the leads against the target, with a reason for each |
| `skills/choose-channels` | 4 | Picks the channel mix from the user's results, the contact data and the industry |
| `skills/write-sequence` | 5 | Sets the mode, offers 3 angles, writes the outline (frames and fallbacks, or final templates) |
| `skills/build-campaign` | 6 | Duplicates the closest structure, fills it, writes the campaign file |
| personalized-message-skill, when installed | 7, 9 | Checks the context of each lead, proposes the message angles, writes, checks and shows the messages (steps 3 to 7), then writes them after the push and reads back (steps 8 and 9) |
| `skills/personalize` | 7 | Without personalized-message-skill: writes each lead's messages, as lead versions or custom attributes |
| `skills/read-company` | 7 | Without personalized-message-skill: reads the website of a company when the message needs what it sells |
| `skills/write-lead-messages` | 9 | Without personalized-message-skill: writes the lead versions, reads them back, switches to custom attributes on Basic |
| `skills/push-leads` | 8 | Pushes the leads, attaches the audience, reads it back |
| `skills/copywriting` | 5, 7 | The writing rules and the self-check |
| `skills/post-to-campaign` | 2, or alone | Reads a LinkedIn post and imports its engagers; alone, the quick campaign on a post |
| `skills/multichannel-campaign-builder` | Alone | The sequence copy only, ready to paste, when there are no leads yet |

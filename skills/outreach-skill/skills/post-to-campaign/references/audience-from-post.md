# Building an Audience from a Post's Engagers (LGM MCP)

How to turn a LinkedIn post into a single La Growth Machine audience containing the people who **liked** and **commented** on it. This runs only when the LGM MCP is connected and the user gave a post URL.

## The tools

- `list_identities` → the connected LinkedIn / email identities. Each import runs *as* one identity.
- `create_audience_from_url(audience, professionalSocialNetworkUrl, identityId, professionalSocialNetworkPostCategory)` → scrapes engagers from a post URL into a named audience.
  - `audience` is a **name, not an ID**. If it does not exist, LGM creates it. If it exists, new leads are **added** to it (merge). This is what lets likers and commenters land in one audience.
  - `professionalSocialNetworkPostCategory` is `"like"` or `"comment"`. One call scrapes one engagement type.
  - The import is **asynchronous** and needs the underlying LinkedIn account connected in La Growth Machine.
  - **It returns only a status (no audience ID).** Resolve the ID by name with `list_audiences` (see below).
- `list_audiences` → every audience of the workspace with `id`, `name`, `size`, `importationPending` and `importStatus`. No required parameters. This is how you get the ID of the audience you just created.
- `get_audience(audienceId)` → import status of one audience, once you have its ID.

## Resolving the audience after the scrape (important)

The create call returns **no `audienceId`**. To get one, call `list_audiences` and match on the exact **name** you passed — it returns `id` and `size`. With that ID, `get_audience` gives the import status and `get_audience_leads` the leads. The import is asynchronous, so a `size` read right after launch is a snapshot, not the final size: say so, and point the user to the audience by name in the LGM Audiences view for the final count.

## The flow

### 1. Pick the identity

Call `list_identities`. If there is exactly one, use it. If there are several, ask the user which LinkedIn account should do the scrape (in English), and use its `identityId`. Do not guess.

### 2. Name the audience

Use a simple, findable convention so the user spots it in their audience list:

```
{PostAuthor}_LinkedIn_{YYYY-MM-DD}
```

- `{PostAuthor}` = the post author's name with spaces removed (from `enrich_post`, e.g. `JaneDoe`).
- `{YYYY-MM-DD}` = the post date if you have it, otherwise today.
- Example: `JaneDoe_LinkedIn_2026-07-15`.

Keep the **same name** for both scrape calls so they merge into one audience.

### 3. Confirm, then scrape both engagement types

Confirm first, because the scrape runs on the user's connected LinkedIn identity:

> "I will scrape the likers and commenters of this post into one audience named `{name}`. This runs on your `{identity}` LinkedIn account. Go?"

On yes, call the tool twice, same `audience` name, same `identityId`, same post URL:

1. `professionalSocialNetworkPostCategory: "like"`
2. `professionalSocialNetworkPostCategory: "comment"`

Order does not matter; both feed the one audience.

### 4. Confirm, resolve the ID, and hand off

Each call returns only a status, not an audience ID. Call `list_audiences` once and match the name you chose to get the `id` and the current `size`. Then:

- Confirm to the user that both scrapes were launched (both returned a success status), under the audience name you chose.
- Tell them the import runs asynchronously and the audience fills in the background — quote the current `size` as a snapshot, not a final figure. If the user asks later, `get_audience` with the resolved ID gives the import status.
- Point them to the [LGM Audiences view](https://app.lagrowthmachine.com/audiences?utm_source=claude_skill&utm_medium=mcp&utm_campaign=post-to-campaign) to watch it populate and see the final count, found by its name.

If `list_audiences` does not show the name yet, the create call has not been processed: wait a moment and call it again before telling the user something failed.

## Edge cases

- **0 leads imported.** The post may have little engagement, or the LinkedIn account may not be connected in La Growth Machine. Tell the user plainly and suggest checking that the LinkedIn identity is connected, then retry.
- **Import blocked or stuck.** LinkedIn rate-limits scraping. If the status does not progress, tell the user it is being throttled and the audience will keep filling in the background; they can proceed with the campaign draft and attach the audience once it is ready.
- **Private or unreachable post.** `enrich_post` or the scrape may return nothing for a non-public post. Say so and ask for a public post URL.
- **No URL, only pasted text.** Scraping is impossible without the URL. Skip audience creation and deliver the sequence copy instead; the user can build the audience later in LGM.

## What the MCP cannot do here

- **No audience ID on creation** → resolve it by name with `list_audiences` before any tool that needs an `audienceId` (covered above).
- **No launch tool, on purpose.** The skill stops at "audience scraped + draft campaign filled + audience attached" (`set_campaign_audience`, the campaign must be READY, then read back with `get_campaign`); launching is done by the user in the LGM app.

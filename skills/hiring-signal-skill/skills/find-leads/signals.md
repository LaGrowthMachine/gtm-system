# Signals

A signal is the reason to write to someone now. The signal chooses where the leads come from. A search by job title
alone carries no signal: it is the means to find the right people once the signal has pointed at a company or a
group.

A signal can be cold. Someone who just changed company may never have heard of us: the lead is cold, the timing is
not.

## How to score an account

Add the strength of every positive signal seen on the same account in the last 30 days. Subtract the negative ones.

| Score | Priority | What to do |
|---|---|---|
| 15 or more | Hot | Same day. A human writes or calls, personalized on the strongest signal. |
| 8 to 14 | Warm | Within 48 hours. Enroll in the sequence of the strongest signal. |
| 4 to 7 | Lukewarm | This week. A light touch, then wait for a second signal. |
| Under 4 | Cold | No action. Keep scoring. |
| Any negative signal | Hold | Check before anything goes out. |

## The signals we can act on from outside

Signals about people who are not customers yet, with a source you can reach from outside. Each signal has a number and
a strength out of 10. Signals read from your own product, CRM or emails are left out here.

| # | Signal | Strength | Act within | Write to | Where the leads come from | State |
|---|---|---|---|---|---|---|
| 1 | A past customer or champion changed company | 9 | 30 days in the role | The person, from someone they know | Customer list matched against a Sales Navigator search | not explored |
| 3, 8 | A person or a company visited the website | 9, 8 | 24 to 48 hours | The visitor | A visitor identification tool (RB2B) | running, in another campaign |
| 14 | A job posting mentions your category or a competitor | 7 | 2 weeks | The hiring manager, never HR | A job scraper on Apify, then the contacts of the company | **to test first** |
| 24 | Comments on a post about the pain we solve | 7 | 48 hours | The commenter | The post URL, imported as an audience | not explored |
| 26 | Engaged with a competitor's content | 7 | 48 hours | The engager | The competitor's post URL, imported as an audience | not explored |
| 29 | Liked or commented your own content | 7 | 24 to 48 hours | The engager | Your post URL, imported as an audience | running, in other campaigns |
| 30 | Posted a negative review about a competitor | 7 | 1 week | The reviewer | A review scraper on Apify | not explored |
| 34 | A lead changed job | 6 | 30 days in the role | The person | Sales Navigator, "changed jobs in the last 90 days" | not explored |
| 35 | New hires in the department | 6 | 2 weeks | The head of the department | Sales Navigator, department headcount growth | not explored |
| 43 | Uses a competitor's product | 6 | No urgency | The owner of the tool | Technology detected on the company website (the actor's company scorer), job ads | not explored |
| 46 | Raised funding | 5 | 30 to 60 days after | The head of sales or growth | A funding database or news alerts | not explored |
| 57 | Attended a LinkedIn event | 5 | Before the event or within days | The attendee | The event page | to test |
| 63 | Talks about the pain we solve on LinkedIn | 5 | 48 hours | The author | A keyword search on posts | not explored |
| 64 | Uses a tool that works well with ours | 5 | No urgency | The owner of the tool | Technology detected on the company website | not explored |
| 77 | Surge in hiring | 3 | 1 month | Context only | A count of open jobs | context, not a trigger |

Negative signals to check before writing: a surge in layoffs (pause 60 to 90 days), negative press (pause 30 days).

## How to use a signal

1. The campaign file names its signal.
2. `find-leads` takes the source of that signal.
3. The opening of the message starts from the signal, when the lead made it public (a job post, a comment, a post).
   A signal we tracked (a visit, an open) sets the timing and is not written in the message.
4. Once a signal has been run for real, write down how in this folder: one short file per signal, with the source,
   the steps and what was learned.

## Signal 14, job postings: the first one to test

Why this one: strength 7. The lead made it public, so the message can cite it. It is also the
signal behind the best cold campaign of the copy analysis (30% of replies on companies hiring).

The chain to test, all on Apify then La Growth Machine:

1. A job scraper finds the companies that are hiring for the roles you look for (for example sales development,
   revenue operations, GTM engineering). Some scrapers filter on company size and industry.
2. For each company, find the hiring manager with the lead finder actor (`icpCompany` plus the job title).
3. Sort, enrich, push, as for any other source.

An opening line, to adapt: "Saw you're hiring a [job title] to work on [mission]. While you look for
that person, here's how [similar company] covered the gap."

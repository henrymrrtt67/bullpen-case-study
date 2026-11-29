# Bullpen: who owns Australian news, and what aren't they covering?

**Live:** [bullpennews.duckdns.org](https://bullpennews.duckdns.org) · **Stack:** ASP.NET Core 10 MVC, EF Core,
SQLite, Docker, Caddy, Stripe, GitHub Actions, Oracle Cloud

Bullpen reads 180 Australian news feeds every 15 minutes, groups articles about the same event across outlets, and
tags each one by **who owns the outlet**. For any story you can see which media groups covered it and, more
tellingly, which didn't.

![Bullpen front page: area picker map and the most widely covered stories, each with a bar showing which owners covered it](images/front-page.png)

## Why I built it

A handful of companies own most of Australia's newsrooms, from the capital-city mastheads down to country weeklies.
Media ownership is easy to talk about in general and hard to see in a single day's news. I wanted a tool that makes
it visible: open the front page and see that a story ran in 40 papers, all owned by one company, or that every
major group covered something except one.

## What it does

- **Groups the same story across outlets** from headlines alone, so one event shows as one card with every outlet
  and owner that covered it.
- **Tags every outlet by owner**: 12 owner groups, from Nine, Seven West Media and Australian Community Media to
  the ABC, SBS and independents. Outlets that block feed readers (most of News Corp) stay listed as disabled so the
  gap is visible.
- **Coverage-gap reports**: widely covered stories (three or more owners) that a given owner didn't run.
- **Local news first**: 157 regional and metro outlets are placed on a map. Readers share a location (rounded to
  about 10 km and kept in a cookie) or pick an area, and stories from nearby outlets move to the top.
- **Daily ownership check**: visits every outlet's home page and flags sites whose ownership markers have changed,
  which is how a sale or merger shows up.
- **Freemium subscriptions**: the news is free; subscribers pay for the analysis.

![Coverage gaps page: for each owner, how many widely covered stories in the last 48 hours none of its outlets ran](images/gaps.png)

## Interesting problems

### Grouping stories without the article text

Feeds give a headline and a short excerpt, and different outlets word the same event very differently. The clusterer
treats two articles as one story when, within 36 hours, their headlines share at least two **distinctive** terms,
with rarity measured by IDF across the current window, and those terms make up a meaningful share of the shorter
headline. Recurring phrases ("Black Friday", "AFLW preliminary final") count as one term, and a thin match must
share a name: a person, place, team or organisation.

Two failure modes shaped the design:

- **Chaining.** If A matches B and B matches C, a naive merge joins A and C even when they're unrelated. Groups only
  merge when at least half their members match each other directly (average linkage), strongest matches first.
- **Syndication.** One regional network can run the same story in 40+ papers. Counted naively, its words look
  common and stop other outlets' versions from joining. Rarity is measured over *distinct* headlines, and identical
  syndicated headlines are always one story.

![A grouped story: 14 articles from 8 outlets in columns by owner, with the owners that didn't run it listed under "Not seen from"](images/story.png)

### Classifying sport by state

"Footy" means Australian rules in Victoria, South Australia, Western Australia, Tasmania and the Northern Territory,
and rugby league in New South Wales and Queensland. The sport classifier reads it by the outlet's state, and
deliberately ignores nicknames shared between codes (Bulldogs, Tigers, Eagles, Lions).

### A business model that respects the publishers' terms

Before charging anyone I read the feed terms of every major owner. Almost all allow personal, non-commercial use
only, so a paywall over their headlines would have been a breach. I changed the model: the news stays free, and
subscribers pay only for features built from Bullpen's own analysis (complete coverage-gap reports, owner filters,
14-day search). I wrote up the research, owner by owner, and the decision in the project's docs.

### Payments that can't drift out of sync

Stripe Checkout handles cards, so card details never reach the app. Stripe reports payments, renewals, cancellations
and failures through a signed webhook, and the app re-fetches the subscription's real state rather than trusting the
event body. Access is checked on every request, so it stops the moment a paid period ends. An hourly background job
catches anything a missed webhook would leave behind.

## Running it for $0 a month

Bullpen runs on a single Oracle Cloud Always Free server.

```mermaid
flowchart LR
    reader([Reader]) -->|HTTPS| caddy[Caddy<br/>auto TLS]
    caddy --> app[ASP.NET Core app]
    app --> db[(SQLite<br/>news + accounts)]
    app -->|polls every 15 min| feeds[180 RSS/Atom feeds]
    stripe[Stripe] -->|signed webhooks| caddy
    app -->|Checkout, portal| stripe
    gh[GitHub Actions] -->|tests pass, SSH| server[deploy.sh]
    server -->|build, health check,<br/>roll back on failure| app
    db -.->|nightly backup| oos[(Object Storage<br/>off-site)]
```

- **Continuous deployment.** Every push to `main` runs the test suite. If it passes, GitHub Actions connects over
  SSH and the server rebuilds while the old version keeps serving, checks the new one answers, and rolls back
  automatically if it doesn't. Caddy holds requests during the restart, so readers see a slow request rather than an error page.
- **Least-privilege deploys.** The deploy key can't open a shell. The server only lets it run the deploy script for
  a commit already on `main`.
- **Backups that a compromised server can't delete.** Nightly backups go to a private Object Storage bucket. The
  server signs in with its own cloud identity, so no keys are stored on it, and its policy allows adding backups,
  not deleting or overwriting them. A lifecycle rule removes copies after 30 days.

## Decisions I didn't make

Some of the choices I'm happiest with are things I left out:

- **No Kubernetes.** One app and a reverse proxy on one server don't need an orchestrator. Docker Compose
  restarts containers, and the pipeline covers deploys and rollback.
- **SQLite, not Postgres.** At this scale SQLite is faster and simpler, and backups are a file copy. Postgres
  becomes worth it when the app needs to run on more than one machine, and I've noted what that move involves.
- **No AI summaries or copied images.** They would add legal exposure (copyright, defamation, suppression orders)
  for little gain. Bullpen shows headlines, short feed excerpts and links back to the publisher.

## Quality

- **377 automated tests** (xUnit, ASP.NET Core integration tests), run on every push and pull request.
- The app refuses to start with an invalid source catalogue, and a test checks the real file.
- About 6,200 lines of application code and 2,400 lines of tests, over 160 commits.

## What I'd do next

- **Sentence embeddings** alongside the current rules, to fix the remaining grouping errors: generic crime headlines
  that merge unrelated incidents, and the same event sometimes split in two.
- **Build images in CI** and push them to a registry, for faster deploys and instant rollbacks.
- **A takedown process**, re-checking articles that publishers remove (for example under a suppression order).
- **Postgres and a second app instance**, once traffic calls for it.

🇬🇧 English | 🇩🇪 [Deutsch](SECURITY.de.md)

# Security

## Reporting a vulnerability

Please **not as a public issue.** Use GitHub's private report instead:
*Security → Report a vulnerability*. The feature is enabled on this
repository, and what you write there is visible only to me.

This is a course for beginners, not a product with an on-call rota. A reply
may take a few days. You get a thank you regardless.

## Which states are maintained

Only `main` and the most recent release.

## First things first: this code is for learning, not for running

The sample code under [`courses/`](courses/) is written to be **understood**,
not hardened. Two courses build a real server:

- `courses/10-rest-api` — a tasks API with Express
- `courses/11-notes-app` — a notes application with Express and SQLite

Neither has **authentication, authorisation, or rate limiting**. They are meant
to run on your own machine while you work through the course. Put them on the
internet unchanged and you have put an open database on the internet. That is
not a flaw in the course — but it needs saying, which is why it says it here.

So the sample code not being hardened is **not** a report. What *is* a report:
the course **teaching an unsafe practice as the right one** — a SQL query built
by string concatenation, say, or unescaped output into the DOM, without naming
it as such. Beginners copy what is written here. A finding like that weighs
more than a hole in a tool only I use.

## The rest of the surface

- **The samples' dependencies.** Each Express course has its own lockfile.
  Dependabot keeps them current and the security alerts are switched on —
  nobody cloning this course should install a known vulnerability along with
  it.
- **CI.** It checks links and the bilingual file pairs.

## What is already in place

| Measure | Where |
|---|---|
| Links and bilingual file pairs are checked | `.github/workflows/ci.yml` |
| Every sample with dependencies has its own lockfile | `courses/*/code/package-lock.json` |
| Dependabot weekly, security alerts, private reporting | `.github/dependabot.yml`, repository settings |

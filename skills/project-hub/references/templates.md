# Templates

Templates in the user's Project Docs database win over these. Use these when the database has none, and during setup.

## Project page

```markdown
## About this project

<What it is and who it is for, in two or three sentences.>

**Next step:** <one action>

**Sources:** <links to related pages>
```

Then add three linked views to the page, each filtered to this project's page URL:

| View | Database | Type | Settings |
|---|---|---|---|
| Roadmap | Project Phases | table | Sort by `Order`; show Phase, Status, Dates, Goal, Done when |
| Docs | Project Docs | table | Show Doc, Type, Status, Phase, Decided on |
| Tasks | tasks database | board | Group by status |

With the Notion MCP server this is `create-view` with `parent_page_id` and a filter such as `FILTER "Project" = "<project page URL>"`. If the agent has no such tool, tell the user to add the linked views by hand.

## PRD

```markdown
## Problem

<Who has the problem, and what it costs them today.>

## Goal and success measures

- <A result you can check>

## Who it is for

## In scope

- <Must have>

## Out of scope

- <Something people might expect that you won't build>

## How it should work

<The main steps a user takes.>

## Risks

## Open questions

- [ ] <Question, and who can answer it>
```

## ADR

```markdown
## Context

<What forces a decision now, and the limits you work within.>

## Options

| Option | Good | Bad |
|---|---|---|
| A | | |
| B | | |

## Decision

<Draft: "Proposed: ...". Accepted: "We will ...".>

## Consequences

- <What gets easier>
- <What gets harder>
- <What would make us look at this again>

## Links

<Replaces or relates to other ADRs.>
```

## RFC

```markdown
## Summary

<The proposal in three sentences.>

## Why now

## Proposal

## Other options considered

## Impact

<Cost, security, data changes, who is affected.>

## Rollout and rollback

## Feedback wanted

- [ ] <Question> - <who> - <by when>
```

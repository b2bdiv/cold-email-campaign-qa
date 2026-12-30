# Cold Email Campaign QA

A Claude skill that checks a cold email campaign before it goes live.

Campaigns often break before the first send: a merge field shows up raw, a sentence goes missing when the tool saves the email, or follow-ups keep going to people who are out of office. This checklist looks for those problems and ends with a pass or fail.

## What it checks

| Step | Looks at |
|---|---|
| Copy | Length, spintax, merge fields, reused phrases, claims |
| Lead list | Opt-outs, verified addresses, fit, a hand check of ten rows |
| Settings | Paused, auto-replies, daily limits, schedule, tracking |
| Read-back | The email the tool saved against the one that was approved |
| Test send | How it looks in Gmail and Outlook |

It is written for Instantly. Most of it works for any cold email tool.

## How to use it

**With Claude Code:** copy `skills/campaign-launch-qa` into `~/.claude/skills/`, then ask Claude to "QA this campaign" and give it the copy and the lead file.

**By hand:** open [the checklist](skills/campaign-launch-qa/SKILL.md) and tick each item.

Claude reports problems. A person still decides whether to start the campaign.

## Who made it

Div Sharma. I run B2B outbound, YouTube and content. [LinkedIn](https://www.linkedin.com/in/b2bdiv)

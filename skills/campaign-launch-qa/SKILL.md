---
name: campaign-launch-qa
description: Pre-launch check for a cold email campaign in Instantly. Covers copy, lead list, campaign settings, a read-back of the stored emails and a test send, then gives a pass or fail. Use before starting a campaign, when someone says "QA this campaign" or "ready to launch?", or after creating or editing a sequence through the API.
---

# Campaign launch QA

Go through every section in order. Any unticked item is a blocker: the campaign does not start. Say which items you checked yourself and which need a person. Never start a campaign: a named person does that.

## A. Copy

- [ ] 80 words or fewer per email, counted with the longest spintax branch and the longest real merge value.
- [ ] At least one spintax block per email. List every combination and check that each one reads properly.
- [ ] No merge field inside a spintax block.
- [ ] Every merge field exists in the lead file and is filled in for every row. Check the file itself, not the brief.
- [ ] No spam-trigger words.
- [ ] No phrase of five or more words reused from an earlier campaign.
- [ ] The opening line doesn't lead with what the reader is doing wrong.
- [ ] No competitor is named.
- [ ] The sender says who they are in the first two sentences.
- [ ] No claim of work that hasn't been done. Offers are in the future tense.
- [ ] Three emails at most.
- [ ] The client approved this exact copy in writing.

## B. Lead list

- [ ] Checked against every sending tool and the CRM today, so nobody who opted out or replied is contacted again.
- [ ] Only addresses verified as valid. No catch-all or unknown results.
- [ ] Every company fits the size and type the copy was written for.
- [ ] Ten random rows checked by hand against LinkedIn and the company website.

## C. Campaign settings

- [ ] Created paused, and still paused now.
- [ ] Stops when an auto-reply comes in (`stop_on_auto_reply` in Instantly).
- [ ] No mailbox is used in two campaigns, and each sends 10 or fewer emails a day.
- [ ] Sends Monday to Friday in the recipient's business hours, in a timezone the tool accepts.
- [ ] Open tracking is off, unless the client asked for it.
- [ ] Opt-out wording is included where the law requires it.

## D. Read-back

Read the campaign back from the tool and compare it with the approved copy. What you wrote is not always what was stored.

- [ ] Every sentence is still there, in every step and variant. Line breaks (`<br>`) are a common cause of missing text.
- [ ] The number of leads in the campaign matches the file.

## E. Test send

- [ ] Sent the first email to one Gmail and one Outlook inbox you own.
- [ ] Sender name, signature, merge fields and links all look right in both.

## Result

```
Campaign: <name>
Result: PASS or FAIL
Blockers: <each failed item and how to fix it, or none>
Needs a person: <items you could not check>
```

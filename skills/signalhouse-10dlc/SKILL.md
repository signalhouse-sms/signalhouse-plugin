---
name: signalhouse-10dlc
description: Register and track 10DLC brands and campaigns, handle rejections and appeals, search, buy, release, or assign Signal House phone numbers, and check campaign health. Use when the user wants to get set up to text in the US, check brand or campaign approval or a campaign's health, appeal a rejection, nudge a stalled review, or buy, release, or assign a number to a campaign. Follows the approval rules in the signalhouse skill.
---

# Signal House 10DLC and numbers

Tools: `list_brands`, `get_brand_status`, `register_brand`, `appeal_brand`, `get_brand_appeal_status`, `list_campaigns`, `get_campaign_status`, `get_campaign_health`, `create_campaign`, `update_campaign`, `delete_campaign`, `appeal_campaign_rejection`, `nudge_campaign`, `list_numbers`, `search_available_numbers`, `purchase_number`, `release_number`, `assign_number_to_campaign`, `get_fee_schedule`, `get_documentation`.

## When to use it

US application-to-person texting from local numbers (10DLC) needs a registered brand (the business), a campaign (the use case) under that brand, and numbers assigned to an approved campaign. Use this skill for any of those steps, or to read their status.

## Required inputs

- The group, resolved as in the signalhouse skill.
- Business details only the user can supply: legal name, tax ID, address, website, contacts, use case, sample messages, and how recipients opt in and opt out. Ask for what the tool's schema requires; never invent values or leave placeholders.
- Registration charges fees and involves outside reviewers (The Campaign Registry and the carriers), so approval takes time.

## Sequence of work

1. Look before creating. Call `list_brands` or `list_campaigns` first, so an existing brand or campaign is not registered, and charged for, twice.
2. Brand: collect the details, show a summary with the fee from `get_fee_schedule`, get approval, then call `register_brand`. Track it with `get_brand_status`.
3. Campaign: confirm the brand's status allows it, collect the use case, description, sample messages, and opt-in and opt-out wording, show a summary with the fee, get approval, then call `create_campaign`. Track it with `get_campaign_status`.
4. Rejections: read the reason from the status tool, explain it, and propose concrete fixes. After approval, call `appeal_brand` or `appeal_campaign_rejection`, then check `get_brand_appeal_status` or `get_campaign_status`.
5. A review that looks stalled: offer `nudge_campaign` once, with the user's approval. Do not nudge repeatedly.
6. Buying numbers: Signal House needs a verified brand, and a subgroup to hold the numbers (find it with `list_subgroups`). Call `search_available_numbers` and present the options. Then call `purchase_number` **without** `confirm`: it returns a preview with the price and a `confirmToken`, and buys nothing. Show that preview. Only after the user approves it, call `purchase_number` again with the same arguments, `confirm: true`, and the token. Confirm the result with `list_numbers`. Purchases are queued, so a new number can take a moment to appear.
7. Releasing a number: name the exact number and say that texting from it stops and that it may not be recoverable. Signal House refuses to release a number that is still assigned to a campaign. Call `release_number` without `confirm` to get the preview, show it, and confirm only after approval.
8. Assigning numbers to a campaign: call `assign_number_to_campaign` **without** `confirm`. It returns a preview of each number and the campaign, and a `confirmToken`, and assigns nothing. It skips numbers that are released or already on a campaign; a number on another campaign has to come off that campaign first. Assigning charges no fee. Show the preview, and only after the user approves it, call again with the same `campaignId` and `phoneNumbers`, `confirm: true`, and the token. Assignment is queued, so confirm it with `list_numbers`. Numbers send under the campaign only once it is `ACTIVE`.
9. `update_campaign` needs approval. `delete_campaign` also returns a preview first, and deleting a campaign cannot be undone.
10. Buying, releasing, assigning, and deleting work only in the user's active Signal House group. If the tool says the target belongs to another group, relay its message and stop.

## Statuses

The status tool's output is the source of truth. Only an `ACTIVE` campaign can send. A status ending in `_FAILED` or `REJECTED` needs a fix or an appeal. Report any status exactly as returned and explain it in plain words.

`get_campaign_health` gives a campaign's health score out of 10, delivery rate, and opt-out rate over the last 7 and 30 days, and with `includeNumbers` also each number on the campaign.

## How to validate the result

Re-read the status after every write. A returned ID means the request was accepted, not that it was approved.

## What to return

The brand, campaign, or number ID, its current status, what happens next, and any fee charged.

## What requires approval

`register_brand`, `create_campaign`, `update_campaign`, `delete_campaign`, `appeal_brand`, `appeal_campaign_rejection`, `nudge_campaign`, `purchase_number`, `release_number`, and `assign_number_to_campaign`, every time. Unattended runs may only read statuses and report changes.

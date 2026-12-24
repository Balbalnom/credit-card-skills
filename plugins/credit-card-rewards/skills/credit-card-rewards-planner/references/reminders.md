# Reminders

Use this reference when the user wants recurring reminders for credit-card benefits, statement credits, annual fees, minimum-spend deadlines, or offer expirations.

## Reminder Inventory

Build a table with:

- Card.
- Benefit or deadline.
- Amount or value.
- Frequency.
- Reset basis: calendar-year, cardmember-anniversary, or statement-cycle.
- Current period end date.
- Enrollment requirement and activate-by date.
- Redemption method.
- Reminder date.
- Owner.
- Notes.

Common reminders:

- Monthly, quarterly, or semiannual dining, rideshare, streaming, airline, hotel, or shopping credits.
- Quarterly category activation.
- Annual travel credit.
- Annual free night, companion certificate, or checked-bag perk.
- Lounge guest policy changes.
- Minimum-spend deadline for welcome bonus.
- Annual fee posting and retention-call window.
- Announced annual-fee or benefit change.
- Downgrade or cancel decision date.
- 0% APR payoff checkpoints.

## Credit Reset Types

Record how often a credit renews (`Frequency`) separately from what starts its clock (`Reset basis`). Two annual credits can lapse on different dates. Confirm both in the current benefit terms, using the sourcing rules in `references/research.md`. Do not infer them from another card or from last year's terms.

| Reset basis | Wording to look for in the terms | Date to get from the user | Period ends |
| --- | --- | --- | --- |
| Calendar-year | "per calendar year", "each calendar month", "January through June" | None | December 31, or the last day of the calendar month, quarter, or half |
| Cardmember-anniversary | "each anniversary year", "cardmember year", "after account anniversary" | Account opening or renewal date, and how the terms define the year | The day before the next anniversary year starts |
| Statement-cycle | "per billing cycle", "per statement period" | Statement closing date | The statement closing date, which may shift between months |

If the terms do not state the basis, ask the user to check the benefit tracker in their issuer account or call the issuer. Mark the basis as unconfirmed until then.

Scheduling rules:

- Treat monthly, quarterly, and semiannual credits as separate allotments. Assume an unused amount lapses at the end of its period unless the terms say it rolls over.
- For calendar-year credits, add one year-end sweep in early December that lists every unused balance lapsing December 31, including the final month, quarter, or half of split credits.
- Check whether the terms count the purchase date, the posting date, or the date a trip or stay is completed. If posting or completion counts, move the reminder earlier.
- For perks that need one-time enrollment, create a single reminder to enroll now, before any qualifying purchase. Start the recurring reminders once the user confirms enrollment.
- For perks with an activate-by date, create reminders 14 and 3 days before it. Track the date the activated benefit ends separately, along with any subscription that will then renew at full price.

## Calendar Design

Prefer calendar reminders for most users:

- Create one recurring reminder for each use-it-or-lose-it credit, matching its frequency and reset basis: about 7 days before a monthly period ends, or 30 days before a quarterly, semiannual, or annual period ends.
- Create one deadline reminder 30, 14, and 3 days before a welcome-bonus minimum-spend deadline.
- Create one annual-fee review reminder 30 days before the expected annual-fee anniversary.
- When an issuer announces a fee or benefit change, record the effective date for existing cardmembers and the date the new fee first posts to this user's account. Create a keep, downgrade, or cancel review 60 days before that posting date, or right away if it is closer. This replaces the 30-day annual-fee review for that year. If a benefit ends or shrinks sooner, add a reminder to use it before that date.
- Include the card name, benefit, amount, and action in the event title.

Example event titles:

`Use Amex Gold dining credit - $10 before month end`

`Review [card] before new annual fee posts on [date] - keep, downgrade, or cancel`

## Cron Design

Use cron only when the user has a machine or server that runs reliably. For macOS laptops, mention that cron may not run while asleep and that calendar reminders are usually more reliable.

Basic monthly cron pattern:

```cron
0 9 1 * * /path/to/reminder-script
```

For email, recommend a script that sends through an authenticated provider or local mail setup. Do not invent credentials. Ask what email service or notification tool the user wants to use.

## Email Content

Monthly email should include:

- Benefits expiring this month, including quarterly, semiannual, and annual credits.
- Enrollments or activate-by dates still open.
- Credits already used, if the user tracks them.
- Minimum-spend progress and deadline.
- Annual fees posting in the next 60 days.
- Cards to consider next only if timing is relevant.

Keep the subject actionable:

`Credit card benefits for May 2026`

## Automation Caution

Do not ask users to store credit-card numbers, passwords, or bank credentials in reminder scripts. If tracking transactions, recommend privacy-preserving manual checkboxes or a reputable personal finance tool with user-controlled permissions.

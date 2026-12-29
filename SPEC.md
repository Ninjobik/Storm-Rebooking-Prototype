# Rebooking helper spec

The helper pulls a cancelled booking, applies the fare rule and proposes flights that fit the party. Numbers in brackets are clauses of the Denver storm waiver bulletin (15 November 2026).

## Rule 1: Pull and show all booking data

- Pull the cancelled flight number and date, origin, destination, `waiver_eligible`, `fare_class`, `fare_paid_usd`, `earliest_acceptable_departure`, onward connection, and the party (adults, children, parents).
- Show the agent all of it, for every flight and party.
- Use the waiver flag as it stands (1.4). If it is missing, say so and stop.

## Rule 2: Offer only valid flights

- Same origin and destination (2.2), and not cancelled (2.3). Label delayed flights.
- Departs at or after `earliest_acceptable_departure` (2.4).
- Waiver bookings only: departs 18 to 23 November 2026 (2.1).

## Rule 3: Fit the party

- Show flights with enough open seats for everyone first, earliest at the top.
- If none fits, or the customer declines those that do, propose splits: fewest flights, then shortest gap.
- Every flight carrying a child must also carry one of that child's parents.
- **Wait** for the agent to record the customer's approval of a split. If declined, show other splits and later whole-party flights.

## Rule 4: Apply the fare rule

- `waiver_eligible` = true: no fare difference or change fee in any fare class (3.1, 3.4). The agent reads out: "There is no fare difference and no change fee."
- `waiver_eligible` = false: any fare class can change, and a higher new fare is collected (4.1). The agent reads out the fare class rule and the total extra, or "There is no extra fare to pay."
- Difference = new fare minus fare paid, per passenger, never below zero, added up for the party.
- **Wait** for the agent to record the customer's approval of any extra amount. If declined, go back to the flights.
- Never quote a refund amount, or promise "no change fee" outside the waiver.

## Rule 5: Confirm and document

- Confirm only when every needed approval is recorded. Choosing another flight clears them.
- Waiver bookings: prepare `STORM WAIVER DEN NOV26` plus the original confirmation number for each new flight (3.6). Never for other bookings (4.4).

## Rule 6: Send to Revenue Management

- Any request for another airport (2.5, 4.3).
- Waiver bookings: travel outside 18 to 23 November, or a request made after 23 November (2.5).
- Other bookings: any request that fails the first two checks in Rule 2 (4.3).

## Assumptions to confirm

- `fare_paid_usd` is per person, and "fits" means enough open seats, not seats together.
- If the data lacks the new fare or who the children and parents are, the agent enters it. If no parent travels, the agent names a responsible adult.
- The helper prepares the rebooking; the agent confirms it in the booking screen.

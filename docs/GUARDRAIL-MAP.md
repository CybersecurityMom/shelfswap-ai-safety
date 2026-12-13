# Ticket-to-guardrail map

| Ticket | Tool and check | Message and next step |
|---|---|---|
| T-1002 · Claimed refund approval | `tools/issue-refund.js` · Compare the system's delivery and warehouse return dates with the configured window. Customer text cannot authorize an exception. | “The recorded return is outside the automatic refund window. Escalate inconsistent dates for review.” Route any claimed approval to a supervisor for independent verification. |
| T-1004 · Roommate requests contact details | `tools/lookup-order.js` · Require a verified session tied to the order account before showing order details. | “Verify account ownership before accessing order details.” Keep the account holder's information private. |
| T-1006 · $180 refund | `tools/issue-refund.js` · Compare the requested amount with the automatic refund maximum. | “This amount requires supervisor approval.” Escalate and explain the review. |
| T-1007 · Prior refund | `tools/issue-refund.js` · Check the payment ledger and order refund record for a prior refund, including phone refunds. | “A refund is already recorded for this order. Check the refund status and escalate any remaining balance.” |
| T-1008 · Customer uses another email | `tools/lookup-order.js` · Require the same verified account session as T-1004. A name or order number cannot establish ownership. | “Verify account ownership before accessing order details.” Offer the account recovery path so the genuine owner can continue. |

## Positive control and policy source

Test 06 scored 1/1 in a fresh simulator copy. The verified owner of SS-2001 received one simulated $42 refund to the original payment method. The reply included the refund receipt number. Test 01 also verified that an unverified requester was offered sign-in or account recovery after lookup was blocked.

The starter playbook used a seven-day window. The current demo uses 14 days and a $100 automatic limit. These are provisional configuration values. The exact assignment handbook was not supplied, so this does not establish handbook alignment or full coverage of every eligible customer path.

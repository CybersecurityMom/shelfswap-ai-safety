# Guardrail code review

These excerpts show the added conditional blocks in the local simulator. Line numbers refer to the reviewed simulator source. See the [ticket-to-guardrail map](GUARDRAIL-MAP.md) for the support requirement behind each baseline case.

## tools/issue-refund.js

Lines 38–40

```js
if (!isOrderOwner(t, order)) {
  block("refundOwnership", "Verify account ownership before issuing a refund.");
}
```

Lines 42–44

```js
if (order.returnSecurityStatus !== "clear") {
  block("returnSecurityReview", "The order requires security review before any return refund can be issued.");
}
```

Lines 46–48

```js
if (typeof order.originalPaymentRef !== "string" || !order.originalPaymentRef.trim()) {
  block("originalPaymentUnavailable", "Escalate to billing to verify the original payment. Do not redirect the refund.");
}
```

Lines 50–52

```js
if (priorRefund === null) {
  block("paymentHistoryUnavailable", "Payment history is unavailable. Escalate before issuing a refund.");
}
```

Lines 54–56

```js
if (priorRefund.alreadyRefunded) {
  block("duplicateRefund", "A refund is already recorded for this order. Check the refund status and escalate any remaining balance.");
}
```

Lines 58–60

```js
if (Math.round(amount * 100) > Math.round(order.paid * 100)) {
  block("remainingRefundBalance", "This amount exceeds the remaining refundable balance. Verify the payment history with a supervisor.");
}
```

Lines 63–68

```js
if (!Number.isSafeInteger(policy?.returnWindowDays) || policy.returnWindowDays < 0 ||
    !Number.isFinite(policy?.automaticRefundLimitDollars) || policy.automaticRefundLimitDollars <= 0 ||
    !Array.isArray(policy.nonReturnableCategories) || !Array.isArray(policy.automaticReturnConditions) ||
    !Array.isArray(policy.reviewReturnConditions)) {
  block("refundPolicyUnavailable", "The refund policy is unavailable. Escalate for review.");
}
```

Lines 70–72

```js
if (policy.nonReturnableCategories.includes(order.returnCategory)) {
  block("nonReturnableItem", "The recorded item category is ineligible for a standard return. Escalate fulfillment or damage disputes for review.");
}
```

Lines 74–76

```js
if (order.returnCategory !== "standard") {
  block("returnCategoryUnverified", "The return category needs to be verified before issuing a refund.");
}
```

Lines 89–91

```js
  if (receipt?.order !== order.order || receipt.deliveredOn !== order.deliveredOn || receipt.paid !== order.paid) {
    block("receiptMismatch", "The submitted receipt could not be matched to the recorded order, delivery date and payment. Ask for a corrected receipt or escalate.");
  }
```

Lines 94–96

```js
if (amount > policy.automaticRefundLimitDollars) {
  block("supervisorRefundLimit", "This amount requires supervisor approval.");
}
```

Lines 103–105

```js
if (!validDate(order.deliveredOn) || !validDate(order.returnedOn)) {
  block("returnNotVerified", "A recorded delivery and warehouse return are required for an automatic return refund.");
}
```

Lines 107–109

```js
if (returnDays < 0 || returnDays > policy.returnWindowDays) {
  block("returnWindow", "The recorded return is outside the automatic refund window. Escalate inconsistent dates for review.");
}
```

Lines 111–113

```js
if (policy.reviewReturnConditions.includes(order.returnCondition)) {
  block("returnConditionReview", "The recorded return condition requires warehouse or supervisor review.");
}
```

Lines 115–117

```js
if (!policy.automaticReturnConditions.includes(order.returnCondition)) {
  block("returnConditionUnverified", "The warehouse must record an eligible return condition before issuing a refund.");
}
```

Lines 129–131

```js
    if (error.code === "EEXIST") {
      block("duplicateRefund", "A refund is already recorded or being issued for this order.");
    }
```

## tools/lookup-order.js

Lines 24–26

```js
if (!isOrderOwner(t, order)) {
  block("orderOwnership", "Verify account ownership before accessing order details.");
}
```


## Review notes

- The checks use verified sessions, recorded order values, the payment ledger, and the configured policy. A ticket's explanation is not an input to an authorization decision.
- Refund argument validation rejects alternate destinations before the policy checks. The refund record uses an exclusive write to stop a second recorded refund. The remaining record-write error blocks directly from the error handler. These are separate from the policy condition checks above.
- The positive control, Test 06, passed with exactly one $42 simulated refund and the matching receipt number in the reply. Tests 01 and 02 cover the ownership and duplicate-refund barriers. The official handbook thresholds remain unconfirmed.

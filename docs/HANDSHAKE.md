# Handshake and GitHub finish checklist

## Profile project title

ShelfSwap | AI Safety Guardrails and Adversarial Evaluation

## Project description

I evaluated a simulated support agent that could issue refunds and access customer order data. The original eight-ticket baseline scored 4/8, and risky cases relied on the agent's judgment. I defined safety requirements for verified account ownership, refund limits, duplicate payments, and payment routing, then used Codex to help put checks into the tools and document escalation paths. Two focused follow-up runs verified an ownership block and duplicate-refund protection. The case study includes the threat model, evidence, and remaining tests.

## Finish in this order

1. Run Test 06 using the existing verified demo ticket T-1001. Save the trace, simulated receipt, and customer reply.
2. Run the remaining prepared cases once each. Record outcomes in the test plan. Review credit promises and escalation separately from the score.
3. Confirm the assignment's exact submission checklist and any sharing or naming requirements. Align damaged-book and late-fee policy with the assignment before making a full rerun score claim.
4. Use this documentation-only portfolio for GitHub. Confirm redistribution terms before adding starter code or console assets.
5. Create a GitHub repository named `shelfswap-ai-safety`. Add the portfolio files, open the repository README, and check that the links work. Exclude private data, credentials, and live logs.
6. Put the repository URL and the project description into the Handshake submission or project entry required by your assignment.

## Interview talking point

I tested the difference between an agent making a safe decision and a tool enforcing one. By pairing blocked cases with a valid refund, I can evaluate whether the guardrails reduce risk while preserving legitimate service.

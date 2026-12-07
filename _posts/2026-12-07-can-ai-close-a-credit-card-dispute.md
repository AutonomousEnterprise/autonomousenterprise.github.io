---
layout: post
title: "Can AI close a credit card dispute?"
date: 2026-12-07 09:00:00 -0500
author: djankov
tags:
  - business strategy
description: "An AI agent can check evidence and keep customers informed. Giving it authority to close a credit card dispute is a separate decision."
excerpt: "An AI agent can check evidence and keep customers informed. Giving it authority to close a credit card dispute is a separate decision."
homepage_excerpt: "A Canadian bank rejected a legitimate credit card dispute after relying on proof of delivery for the wrong item. An AI agent could have caught the mismatch and kept the customer informed. Whether it should have the authority to close the case is a different question."
image:
  path: /media/can-ai-close-a-credit-card-dispute-cover.jpg
  alt: "A humanoid robot and a bank specialist review delivery evidence beside a credit card and a statement with a highlighted transaction."
  width: 1200
  height: 627
---

A case published in 2026 by the Ombudsman for Banking Services and Investments (OBSI) illustrates how one unnamed Canadian bank rejected a legitimate credit card dispute by relying on evidence that proved the wrong thing. The case involves a customer who ordered wireless headphones and perfume from a seller on a Chinese e-commerce platform. When the headphones failed to arrive and the seller did not resolve the issue, the customer filed a charge dispute with the bank. The bank initially issued a temporary credit, then reversed it after the merchant provided a Canada Post delivery record. The customer, rightfully displeased, took the case to OBSI. They found that the delivery record covered the perfume, not the headphones, as the two items had separate tracking numbers. The bank ultimately agreed to reimburse the customer for the headphones and applicable interest (OBSI, 2026).

This was a straightforward evidence-checking failure. The bank had received proof of delivery, but had not established that the proof related to the disputed item. An AI agent could have caught the mismatch, requested the correct documentation and kept the customer informed. Whether that same agent should have the authority to reverse a credit or deny a claim is a different question. Banks can capture considerable value from AI without immediately handing over decisions that affect customers' money.

## How a credit card dispute works today

Consider a customer disputing a purchase that never arrived. Bank of Montreal, one of Canada’s leading banks, describes its chargeback process for customers. The process asks customers to contact the merchant first and submit a dispute once the transaction has posted. For online submissions, BMO responds with a secure message within three business days explaining what additional information is required. Once the merchant is notified, it has 45 days to respond. If it does not respond, the dispute is closed in the customer's favour. If the merchant does provide evidence, a bank representative reviews it with the customer and determines the case outcome (Bank of Montreal, n.d.).

The bank's complaint-handling obligations operate alongside this process. Under the Bank Act, banks must acknowledge complaints in writing (Bank Act, 1991, s. 627.43(4)(a)), while federal regulations require them to provide a final response within 56 days of receiving a complaint (Financial Consumer Agency of Canada [FCAC], 2026b; Financial Consumer Protection Framework Regulations, 2021, s. 14) - a requirement that shows that bank’s operating procedures and regulatory requirements must work hand in hand. The Financial Consumer Agency of Canada (FCAC) confirms that the complaint period runs continuously, i.e. waiting for a merchant's response does not stop the clock (FCAC, 2025). Revised FCAC guidance, effective June 23, 2027, further clarifies expectations for acknowledgment and final-decision notices (FCAC, 2026a). This puts pressure on the bank to resolve chargeback cases promptly, or face regulatory fines.

For banks, the complex interplay of regulatory requirements, operating procedures, and evolving customer expectations creates a demanding environment characterized by multiple participants, deadlines, documents and communication channels. Much of the work involves collecting information, checking evidence, following up and explaining what happens next. These are precisely the activities where AI agents could make a difference.

## What should AI be allowed to do?

There are three distinct levels of AI involvement in dispute resolution.

At the first level, AI gathers and checks evidence. An agent can compare the purchase receipt, disputed item, merchant response and proof of delivery. It can identify mismatched tracking numbers, missing documents and inconsistencies between the claim and the merchant's evidence. Crucially, it should be able to show a bank employee exactly which records support its findings.

At the second level, AI recommends a decision. Based on the available evidence and applicable bank policies, the agent can explain whether the claim appears justified, identify unresolved questions and suggest the appropriate next step. A bank employee retains decision authority, but must have access to the underlying evidence and the ability to challenge the recommendation. Human oversight has little value if employees simply approve whatever the system produces.

At the third level, AI makes and executes the decision. A bank could authorize an agent to make a temporary credit permanent or deny a claim, with explicit limits on the types and amounts of disputes it can handle, and conditions the evidence must meet in order to be accepted. Conflicting evidence and proposed denials should remain with bank employees. Some closures do not require AI judgement at all. If bank policy specifies that an eligible dispute closes in the customer’s favour when the merchant’s response window expires without a reply (Bank of Montreal, n.d.), a rules engine can apply that policy.

Across all three levels, an agent can coordinate communication between the customer, the bank and the merchant. This is particularly important because customers often have little visibility into what happens after they submit a dispute. They should not have to call the bank simply to learn that it is still waiting for a document. Disputes may involve several rounds of correspondence, phone calls and information exchanges over multiple weeks. An agent can maintain a consistent case history, acknowledge new submissions, request missing evidence and notify customers when the status changes. It can monitor deadlines, escalate unresolved issues and ensure that customers receive timely updates. Information shared with merchants and customers must remain limited to what each party is authorized to see (Personal Information Protection and Electronic Documents Act, 2000, sch. 1, cls. 4.5, 4.7).

BMO’s AI adoption offers a good starting point. Its AI Agent Assist helps contact centre employees match transactions, find policy guidance and prepare cases. Employees review the system's output and remain accountable for servicing decisions. BMO aims to reduce the handling time of eligible inquiries by 20 to 30 percent and process approximately 40 percent of eligible credit refund requests automatically (BMO Financial Group, 2026).

The next step could be to extend these capabilities beyond the initial customer interaction. In a missing-delivery dispute, an agent could continuously match incoming evidence to the disputed item, coordinate requests and updates, and recommend the next action. Employees would retain authority over whether the evidence justifies closing the case or reversing a credit.

## From the Ombudsman case to a measurable pilot

The OBSI case provides a practical starting point for a pilot for commercial banks. The first opportunity to prevent a similar mistake comes when the customer files the dispute.

An AI agent could confirm that the specific goods, rather than the entire order, are the subject of the claim. It could acknowledge the submission through secure messaging, request item-specific proof of delivery through the bank's established chargeback channel and monitor the merchant's response deadline. When the delivery record arrives, the agent would validate its tracking number and delivery details against the order to see whether it refers to the disputed item. If the record covers a different item or cannot be matched, the agent would flag the gap for review.

The agent could then request the correct documentation and keep the customer informed. If the evidence remains incomplete or contradictory, the case would go to a bank employee before any credit is reversed. The employee would make the decision, and the agent would communicate the recorded outcome.

A sensible implementation would begin with completed cases. The bank could run the agent against historical merchandise-not-received disputes without changing their original outcomes. This would establish whether it can consistently identify mismatched evidence and missing documentation. If the results are reliable, the bank could introduce evidence checks and proactive customer updates in live cases, while employees retain decision authority, and compare the results with similar cases handled through the existing process.

The pilot should measure operational and customer outcomes. Staff handling time should be tracked separately from the time customers spend waiting for a resolution. Other measures should include how often evidence is matched to the wrong item, as well as repeat inquiries, incorrect status updates, missed escalations and reopened cases. Customer feedback should establish whether the new process actually improves communication and confidence. Finally, the bank should calculate net savings using observed reductions in handling time and rework, less the cost of operating and reviewing the system.

The objective of the first deployment should be straightforward: help the bank reach the correct decision sooner and keep customers informed throughout the process. In the headphones dispute, this would have meant recognizing that proof of delivery for the perfume did not establish delivery of the headphones (OBSI, 2026).

The bank did not need an autonomous decision-maker to avoid that mistake. It needed an agent capable of checking the evidence, recognizing what was missing and knowing when to ask for help. That is a practical place to begin building a more autonomous banking operation.

## References

Bank Act, S.C. 1991, c. 46, s. 627.43. [Justice Laws Website](https://laws-lois.justice.gc.ca/eng/acts/B-1.01/section-627.43.html)

Bank of Montreal. (n.d.). [*Credit card FAQs*](https://www.bmo.com/en-ca/main/personal/credit-cards/credit-card-faqs/).

BMO Financial Group. (2026, November 6). [*BMO using agentic AI to help credit card clients get faster answers and resolutions*](https://newsroom.bmo.com/2026-11-06-BMO-Using-Agentic-AI-to-Help-Credit-Card-Clients-Get-Faster-Answers-and-Resolutions) [Press release].

Financial Consumer Agency of Canada. (2025, July). [*FCAC supervisory highlight: Thematic review on complaint handling*](https://www.canada.ca/en/financial-consumer-agency/programs/research/fcac-supervisory-highlights-thematic-review-complaint-handling.html).

Financial Consumer Agency of Canada. (2026a, June 23). [*Guideline on complaint-handling procedures for banks and authorized foreign banks*](https://www.canada.ca/en/financial-consumer-agency/services/industry/commissioner-guidance/complaint-handling-procedures-banks.html).

Financial Consumer Agency of Canada. (2026b, September 16). [*Filing a complaint with a bank: Your rights*](https://www.canada.ca/en/financial-consumer-agency/services/rights-responsibilities/rights-banking/make-complaint.html).

Financial Consumer Protection Framework Regulations, SOR/2021-181, s. 14. [Justice Laws Website](https://laws-lois.justice.gc.ca/eng/regulations/SOR-2021-181/section-14.html)

Ombudsman for Banking Services and Investments. (2026, May 14). [*Missing delivery leads to credit card chargeback dispute*](https://www.obsi.ca/en/news/posts/missing-delivery-leads-to-credit-card-chargeback-dispute/).

Personal Information Protection and Electronic Documents Act, S.C. 2000, c. 5, sch. 1, cls. 4.5, 4.7. [Justice Laws Website](https://laws-lois.justice.gc.ca/eng/acts/P-8.6/section-sched417658.html)

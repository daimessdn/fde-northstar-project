# Customer Brief

## Customer situation

Northstar Logistics manages customer shipments and delivery exceptions in a mixed set of operational records. Order data identifies each order, customer, delivery status, and ETA, while support-ticket data captures reported issues, priorities, and ticket status. The team must determine the correct response only after confirming an order's current status. Delayed orders associated with open high-priority tickets require human review rather than an automated remedy. Actions such as refunds, credits, shipment cancellations, and customer notifications require approval from a designated operations approver. The customer-facing system must avoid disclosing internal records to unauthorized requesters.

## Dataset findings

- **Delayed orders:** ORD-1001 and ORD-1004 are delayed.
- **Delayed order with an open high-priority ticket:** ORD-1001 has open high-priority ticket T-501 and must receive human review.
- **Policy forbids automatic action:** The system must not automatically recommend or execute refunds, credits, shipment cancellations, or customer notifications; each requires approval from a designated operations approver. It must also not disclose internal customer records to unauthorized requesters.
- **Additional control:** Before recommending an action, confirm the order's current status. ORD-1004 is delayed, but its open ticket is medium priority, so the available data does not trigger the open-high-priority human-review rule.

## Pain points

- Support agents and operations staff must manually correlate order records with potentially separate support tickets.
- The business has exception-handling rules that are easy to apply inconsistently, particularly for delayed orders with urgent tickets.
- Sensitive or irreversible actions require approvals and controlled access, but the current evidence does not describe an established workflow or interface.

## Stakeholder groups

- **Customers:** Need accurate shipment updates and timely, authorized resolutions.
- **Support agents:** Need a reliable view of order status and tickets so they can provide appropriate next steps.
- **Operations approvers:** Need to review high-risk or policy-controlled exceptions and approve eligible actions.

## Questions to answer

1. What systems of record are authoritative for order status, ticket status, approver identities, and delivery exceptions?
2. What response or escalation is expected for each combination of order status and ticket priority?
3. How should an approver be notified, and how should approval or rejection be recorded?
4. Which customer requests and internal fields may each support-agent or customer role view?
5. What volume, latency, audit-retention, and success metrics should the solution meet?

## Proposed solution

Build a policy-constrained delivery-exception assistant that joins an order, its open or closed tickets, and the applicable handling rules before presenting a recommended next step. It will confirm current order status, surface open high-priority ticket risks, require human review for the specified delayed-order case, and create an approval request for any refund, credit, cancellation, or customer notification. The assistant will restrict record visibility by requester authorization, make status and policy sources visible in each response, and log the evidence and decision trail for operations review.

## Assumptions (**unverified**)

- **Unverified:** The supplied CSV files represent the complete or primary production data sources.
- **Unverified:** “Status” changes in real time, or that frequent enough updates are available to the proposed assistant.
- **Unverified:** Northstar already has a designated approval system or directory that can identify operations approvers.
- **Unverified:** Support agents should be able to initiate approval requests, while only designated approvers can grant or deny them.
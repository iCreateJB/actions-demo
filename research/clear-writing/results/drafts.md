# TerraClear winning drafts

Prompt version: **terraclear_v1_hardened** (PREFIX harden of v1; also in `prompts/terraclear_final.md`).
Condition: PREFIX applied, then SUFFIX revise pass; T4 got one extra cadence revise. Final revised text only.

## T1_apology_email

Subject: Order #4821 will arrive March 12 (was February 28)

Your shipment for order #4821 will arrive March 12 instead of February 28 because a carrier hub flooded. We're sorry for the delay.

We will apply a 10% credit on this invoice if you want it. Reply if you would like the credit noted before we invoice.

## T2_status_update

Production cutover is blocked; the April 8 demo is still scheduled, and two decisions are due now.

API migration is 70% done and staging is green. Legal must approve or reject the DPA addendum by April 3, or cutover slips. The analytics dashboard is delayed because the BI contractor is sick; using internal engineering as backup adds about five days—please decide whether to switch.

Customer Success needs an FAQ draft by April 5. Next demo is April 8. Freeze window is April 15–17.

## T3_plain_explain

A vector database stores and searches embeddings: lists of numbers that represent the meaning of text, images, or similar data.

SQL is built for exact filters and joins—rows where status equals open, or user_id equals 42. A vector database answers similarity: given one item, which stored items are closest in meaning. Teams use that for semantic search, recommendations, and “find related documents.” You create the vectors with an embedding model, then store and query them in the vector database.

Do not use one when you mainly need exact filters, joins, and aggregations on structured fields; ordinary SQL is simpler and enough.

## T4_slop_rewrite

The Q2 roadmap will explore adjacent opportunities while we maintain our north-star metrics, the few measures that define success. Our team has improved cross-functional alignment. Success means transformative value: real change for the business. Shipping features is only one piece.

## T5_proposal_blurb

Cobalt Lane’s 40-person logistics team still compiles weekly reports in spreadsheets, so figures arrive late, disagree across owners, and cost hours better spent on operations.

Move weekly reporting to a shared dashboard in three phases. Phase 1 maps today’s sheets, locks metric definitions, and drafts the layout with your leads (8 person-days). Phase 2 connects data sources, builds the views, and checks numbers against current spreadsheets with a small pilot group (15 person-days). Phase 3 trains the team, retires spreadsheets for the weekly pack, and names dashboard owners (7 person-days).

We need one point of contact, current report templates plus data access, and 2–3 hours a week from stakeholders in phases 1 and 2 to confirm definitions and review drafts.

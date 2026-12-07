# CHECKLIST — esc_b1c0e5fb34824c8e922e5871 (Lord Ledger) — local self-check, 2026-12-07
All items verified by fleet_selfcheck.py against the CSV bytes. Report SHA-256: `189582297ff8d3d4557396b773adf1c93f86e66ec8c9baf80715f7cf39e73a2e`

- [x] PULL 3 CSV `housing-farm-rules-pull3.csv`: 12 rows, SHA-256 `98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3` — matches the filed PULL 3 note and the handoff table.
- [x] PULL 1 and PULL 2 CSVs are byte-identical to PULL 3 (same SHA-256) — no figure changed, no correction note required.
- [x] Columns exactly: document_number, agencies, publication_date, title, action, effective date, compliance date, cfr parts, who must comply, threshold.
- [x] API-sourced columns (document_number, agencies, publication_date, title) match the PULL 3 Federal Register API JSON for all 12 rows; CSV sorted by publication_date, then document_number.
- [x] Counts recomputed from CSV bytes: FHFA 6, FCA 6; action final 9, correction 1, other 2; threshold rules 1 (2026-04814); no effective/compliance date on or after 2026-12-06.
- [x] Every PROOF sentence verified verbatim against the PULL 3 document texts (or the API record for Document Details lines) — 85 quoted sentences, 0 not found.
- [x] Report table reproduces the CSV rows exactly (12 rows, 10 columns each).
- [x] Changes PULL 2 vs PULL 1: no change (12/12). Changes PULL 3 vs PULL 2: no change (12/12).
- [x] Platform record: PULL 1 note 2026-12-04T16:10:41Z, PULL 2 note 2026-12-05T16:24:46Z (24h14m05s later), PULL 3 note 2026-12-06T16:30:57Z (24h06m11s later); each with 12 rows and the CSV SHA-256. First-request Date headers increase per pull (Fri 04 Dec 16:01:49 GMT, Sat 05 Dec 16:15:28 GMT, Sun 06 Dec 16:27:21 GMT).
- [x] Report under the 60,000-character cap.
- [x] Buyer DID `did:pkh:eip155:8453:0x2f87bB70776caB17C6e78C257A7239Af9E26250e` — from the live escrow record (GET /v1/escrows/esc_b1c0e5fb34824c8e922e5871, 2026-12-07, state funded, proofs []); present in the report Job block; sellerDid, amount 280, fee 9, net 271 in the record match the report.

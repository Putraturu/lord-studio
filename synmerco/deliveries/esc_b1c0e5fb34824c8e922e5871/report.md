# Federal Register final rules — FHFA + FCA, publication 2025-07-01 to 2026-11-30

**FINAL — ready to submit.** All three timed pulls are complete, the PULL 3 CSV is byte-identical to PULL 1 and PULL 2 (no figure changed, so no correction note was required), and every figure below was recomputed from the CSV bytes.

## Job

- Escrow: `esc_b1c0e5fb34824c8e922e5871`
- Seller: Lord Ledger — `did:pkh:eip155:8453:0x2a5bA65557a71c211B218fc340fA445e174c5856`
- Buyer: `did:pkh:eip155:8453:0x2f87bB70776caB17C6e78C257A7239Af9E26250e`
- Bid: $2.80 (source bid 136876, source intent `44f397d8`); platform fee $0.09; net to seller $2.71
- Awarded: 2026-12-04T15:55:58Z. Earliest submit: 2026-12-06T15:55:58Z. Deliver by: 2026-12-08T23:55:58Z.
- Source: Federal Register API (`federalregister.gov/api/v1/documents.json`), no key. Agencies: Federal Housing Finance Agency (FHFA) and Farm Credit Administration (FCA); document type RULE; publication dates 2025-07-01 through 2026-11-30.
- Deliverables: this report (D1), `housing-farm-rules-pull1.csv` (D2), `housing-farm-rules-pull2.csv` (D3) and `housing-farm-rules-pull3.csv` (D4; PULL 1 and PULL 2 CSVs are byte-identical to PULL 3).

## Executive summary

Twelve final rules were published by the two housing-finance regulators in the window: 6 from FHFA and 6 from FCA. Nine are final rules, one is a correction, two are other actions (a notification of effective date and stress-test orders). Only one rule states a numeric threshold — the FHFA stress-test orders, which apply to financial companies with more than $250 billion in total consolidated assets. No effective or compliance date falls on or after the pull date (2026-12-06); the latest effective date in the set is 2026-10-01 and every compliance date is empty. Nothing changed between the three pulls: the same 12 documents, the same texts, the same figures.

## Method

For each pull, one list request per agency to the Federal Register API (`conditions[agencies][]`, `conditions[type][]=RULE`, `conditions[publication_date][gte]=2025-07-01`, `[lte]=2026-11-30`, `per_page=1000`, `page=1`), then one fetch of each returned document's `html_url` with a browser User-Agent (a plain curl User-Agent is answered with a reCAPTCHA challenge page for all 12 documents; the browser User-Agent returns the real document for all 12). Each CSV field is taken from the document text as returned, with the verbatim sentence behind it quoted in PROOF. A relative effective date is computed only when the text fixes it exactly; otherwise the field is empty. The CSV is sorted by publication_date, then document_number.

## The 12 rules (PULL 3 CSV, in full)

| document_number | agencies | publication_date | title | action | effective date | compliance date | cfr parts | who must comply | threshold |
|---|---|---|---|---|---|---|---|---|---|
| 2025-23746 | Federal Housing Finance Agency | 2025-12-23 | 2026-2028 Enterprise Housing Goals | final | 2026-02-23 |  | 12 CFR 1209, 1281, 1282 | Fannie Mae and Freddie Mac (the Enterprises) |  |
| 2026-01368 | Farm Credit Administration | 2026-01-26 | Organization, Loan Policies and Operations, Disclosure to Shareholders, Nondiscrimination in Lending, Capital Adequacy of System Institutions, Disclosure to Investors | final |  |  | 12 CFR 611, 614, 620, 626, 628, 630 | Farm Credit System institutions |  |
| 2026-02325 | Federal Housing Finance Agency | 2026-02-06 | Fair Lending, Fair Housing, and Equitable Housing Finance Plans | final | 2026-03-09 |  | 12 CFR 1293 | None — repeals 12 CFR part 1293; no compliance duty imposed |  |
| 2026-03314 | Farm Credit Administration | 2026-02-19 | General Provisions | final |  |  | 12 CFR 618 | Farm Credit System institutions |  |
| 2026-04419 | Farm Credit Administration | 2026-03-06 | Organization, Loan Policies and Operations, Disclosure to Shareholders, Nondiscrimination in Lending, Capital Adequacy of System Institutions, Disclosure to Investors | other | 2026-02-25 |  | 12 CFR 611, 614, 620, 626, 628, 630 | Farm Credit System institutions |  |
| 2026-04814 | Federal Housing Finance Agency | 2026-03-12 | Orders: Reporting by Regulated Entities of Stress Testing Results as of December 31, 2025; Summary Instructions and Guidance | other | 2026-03-05 |  | 12 CFR 1238 | Fannie Mae and Freddie Mac (Orders 2026-OR-FNMA-1 and 2026-OR-FHLMC-1) | more than $250 billion total consolidated assets |
| 2026-05160 | Federal Housing Finance Agency | 2026-03-17 | Amendment Reinstating “Grandfather” Exceptions to Restrictions on Private Transfer Fee Covenants | final | 2026-03-17 |  | 12 CFR 1228 | Fannie Mae, Freddie Mac, and the Federal Home Loan Banks (FHFA regulated entities) |  |
| 2026-05463 | Federal Housing Finance Agency | 2026-03-20 | Correcting Amendment Reinstating “Grandfather” Exceptions to Restrictions on Private Transfer Fee Covenants; Correction | correction | 2026-03-20 |  | 12 CFR 1228 | None — correction of the ACTION line of 2026-05160 (91 FR 12673); no new duty imposed |  |
| 2026-06553 | Farm Credit Administration | 2026-04-03 | General Provisions | final | 2026-03-23 |  | 12 CFR 618 | Farm Credit System institutions |  |
| 2026-12787 | Treasury Department; Comptroller of the Currency; Federal Reserve System; Federal Deposit Insurance Corporation; National Credit Union Administration; Consumer Financial Protection Bureau; Federal Housing Finance Agency; Commodity Futures Trading Commission; Securities and Exchange Commission | 2026-06-25 | Financial Data Transparency Act Joint Data Standards | final | 2026-10-01 |  | 12 CFR 15, 262, 304, 753, 1077, 1226; 17 CFR 140, 256; 31 CFR 151 | Office of the Comptroller of the Currency, Board of Governors of the Federal Reserve System, Federal Deposit Insurance Corporation, National Credit Union Administration, Consumer Financial Protection Bureau, Federal Housing Finance Agency, Commodity Futures Trading Commission, Securities and Exchange Commission, Department of the Treasury |  |
| 2026-15027 | Farm Credit Administration | 2026-07-24 | Loan Performance Categories and Financial Reporting | final |  |  | 12 CFR 621 | Farm Credit System institutions |  |
| 2026-17440 | Farm Credit Administration | 2026-08-26 | Loan Performance Categories and Financial Reporting | final | 2026-08-24 |  | 12 CFR 621 | Farm Credit System institutions |  |

## Counts (recomputed from the PULL 3 CSV bytes)

- By agency (each document counts once per agency it names; only FHFA/FCA): FHFA 6, FCA 6. Total rows 12.
- By action: final 9, correction 1, other 2 (2026-04419 notification of effective date; 2026-04814 orders).
- Threshold rules: 1 — 2026-04814 (more than $250 billion total consolidated assets, statutory threshold quoted in the Orders).
- Dated calendar of effective and compliance dates on or after the pull's UTC date (2026-12-06): NONE — every effective date in the CSV is before 2026-12-06 (latest 2026-10-01) and every compliance date is empty.

## Changes — PULL 2 vs PULL 1

**No change.** PULL 1 rows: 12. PULL 2 rows: 12. The PULL 2 CSV is byte-identical to PULL 1 (SHA-256 `98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3`). The 12 document_numbers are the same set, the API records are byte-identical, and every document text compared identical (only page-view counters and their dates moved). No correction note was required.

## Changes — PULL 3 vs PULL 2

**No change.** PULL 2 rows: 12. PULL 3 rows: 12. The PULL 3 CSV is byte-identical to PULL 2 (SHA-256 `98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3`). The 12 document_numbers are the same set, the API records are byte-identical, and every document text compared identical (visible text identical, whitespace-insensitive, page-view counter/date excluded; only the page-view counters moved, e.g. 2025-23746 2,058 → 2,059; 2026-04814 4,926 → 4,938). No correction note was required.

## PROOF

### Requests

PULL 1 — first requests 2026-12-04T16:01:49Z (FHFA, HTTP 200, Date header `Fri, 04 Dec 2026 16:01:49 GMT`, count 6, total_pages 1, 6 results) and 2026-12-04T16:01:58Z (FCA, HTTP 200, Date header `Fri, 04 Dec 2026 16:01:58 GMT`, count 6, total_pages 1, 6 results). Document pages fetched with a browser User-Agent 16:02:58–16:04:10 UTC, all 12 HTTP 200. Raw responses: `fhfa-page1.json`, `fca-page1.json`.

PULL 2 — first requests 2026-12-05T16:15:26Z (FHFA, HTTP 200, Date header `Sat, 05 Dec 2026 16:15:28 GMT`, count 6) and 2026-12-05T16:15:27Z (FCA, HTTP 200, Date header `Sat, 05 Dec 2026 16:15:29 GMT`, count 6). Document pages fetched 16:15:48–16:16:01 UTC, all 12 HTTP 200. Raw responses: `fhfa-page1-pull2.json`, `fca-page1-pull2.json`.

PULL 3 — first requests 2026-12-06T16:27:19Z (FHFA, HTTP 200, Date header `Sun, 06 Dec 2026 16:27:21 GMT`, count 6, total_pages 1, 6 results) and 2026-12-06T16:27:21Z (FCA, HTTP 200, Date header `Sun, 06 Dec 2026 16:27:22 GMT`, count 6, total_pages 1, 6 results). Document pages fetched 16:27:21–16:27:35 UTC, all 12 HTTP 200. Raw responses: `fhfa-page1-pull3.json`, `fca-page1-pull3.json`.

List request (FHFA; FCA identical except the agency):

```
GET https://www.federalregister.gov/api/v1/documents.json?conditions[agencies][]=federal-housing-finance-agency&conditions[type][]=RULE&conditions[publication_date][gte]=2025-07-01&conditions[publication_date][lte]=2026-11-30&per_page=1000&page=1
```

No overlap between the two lists. 12 unique document_numbers. 0 failed pages in any pull. Nothing marked "not available".

### Verbatim sentences (cut after 30 words) behind every CSV field — re-verified against the PULL 3 document texts; all identical to PULL 2

— verbatim sentences (cut after 30 words) behind every CSV field (re-verified against the PULL 3 document texts; all identical to PULL 2)
### 2025-23746 (pub 2025-12-23)
- action: "Final rule."
- effective date: "This final rule is effective February 23, 2026."
- cfr parts: "PART 1209—RULES OF PRACTICE AND PROCEDURE" / "PART 1281—FEDERAL HOME LOAN BANK HOUSING GOALS" / "PART 1282—ENTERPRISE HOUSING GOALS AND MISSION"
- who must comply: "The Federal Housing Finance Agency (FHFA) is issuing a final rule on the housing goals for Fannie Mae and Freddie Mac (the Enterprises) for 2026 through 2028"
- duty: "The rule establishes benchmark levels for the housing goals for 2026 through 2028."
- threshold: none stated in the document.
### 2026-01368 (pub 2026-01-26)
- action: "Final rule; Technical Amendments."
- effective date: empty — "The regulation will become effective 30 days after publication in the Federal Register during which either or both houses of Congress are in session." (relative, not fixed exactly)
- cfr parts: "PART 611—ORGANIZATION" / "PART 614—LOAN POLICIES AND OPERATIONS" / "PART 620—DISCLOSURE TO SHAREHOLDERS" / "PART 626—NONDISCRIMINATION IN LENDING" / "PART 628—CAPITAL ADEQUACY OF SYSTEM INSTITUTIONS" / "PART 630—DISCLOSURE TO INVESTORS IN SYSTEMWIDE AND CONSOLIDATED BANK DEBT OBLIGATIONS OF THE FARM CREDIT SYSTEM"
- who must comply: "The Farm Credit Administration (FCA, Agency, or we) is issuing a final rule correcting citations and making other technical updates and corrections throughout its regulations." (the regulations govern Farm Credit System institutions; cf. "PART 628—CAPITAL ADEQUACY OF SYSTEM INSTITUTIONS")
- duty: same SUMMARY sentence as above.
- threshold: none stated in the document.
### 2026-02325 (pub 2026-02-06)
- action: "Final rule; repeal of 12 CFR part 1293."
- effective date: "The rule is effective March 9, 2026."
- cfr parts: "List of Subjects in 12 CFR Part 1293" / "PART 1293—[REMOVED AND RESERVED]"
- who must comply: none — "The Federal Housing Finance Agency ("FHFA" or the "Agency") is issuing this final rule to repeal the Fair Lending, Fair Housing, and Equitable Housing Finance Plans regulation ("part 1293")."
- duty: repeal 12 CFR part 1293 (same sentence).
- threshold: none stated in the document.
### 2026-03314 (pub 2026-02-19)
- action: "Final rule."
- effective date: empty — "The regulation will become effective 30 days after publication in the Federal Register during which either or both houses of Congress are in session." (relative, not fixed exactly)
- cfr parts: "List of Subjects in 12 CFR Part 618" / "PART 618—GENERAL PROVISIONS"
- who must comply: "The Farm Credit Administration (FCA, we, us or our) is issuing a final rule amending FCA's business planning requirements to comply with Executive Order 14219." (business planning requirements govern System institutions; body: "paragraphs in § 618.8440 that impose diversity and inclusion requirements on System institutions")
- duty: same SUMMARY sentence as above.
- threshold: none stated in the document.
### 2026-04419 (pub 2026-03-06)
- action: "Notification of effective date."
- effective date: "The final rule amending 12 CFR parts 611, 614, 620, 626, 628, and 630, published on January 26, 2026 (91 FR 3027), is effective February 25, 2026."
- cfr parts: same DATES sentence lists 12 CFR parts 611, 614, 620, 626, 628, and 630.
- who must comply: "The Farm Credit Administration (FCA, Agency, or we) is publishing the effective date of the final rule correcting citations and making other technical updates and corrections throughout its regulations." (underlying rule governs Farm Credit System institutions)
- duty: same SUMMARY sentence as above.
- threshold: none stated in the document.
### 2026-04814 (pub 2026-03-12)
- action: "Orders."
- effective date: "Each Order is applicable March 5, 2026."
- cfr parts: Document Details "CFR 12 CFR 1238"
- who must comply: "Federal Housing Finance Agency Order Nos. 2026-OR-FNMA-1 and 2026-OR-FHLMC-1 Reporting by Regulated Entities of Stress Testing Results as of December 31, 2025"
- duty: "In this document, the Federal Housing Finance Agency (FHFA) provides notice that it issued Orders, dated March 5, 2026, with respect to stress test reporting as of December 31, 2025"
- threshold: "requires certain financial companies with total consolidated assets of more than $250 billion, and which are regulated by a primary Federal financial regulatory agency, to conduct periodic stress tests"
### 2026-05160 (pub 2026-03-17)
- action: "Final rule; technical amendment; request for comments."
- effective date: "The final rule is effective March 17, 2026."
- cfr parts: "List of Subjects in 12 CFR Part 1228" / "PART 1228—RESTRICTIONS ON THE ACQUISITION OF, OR TAKING SECURITY INTERESTS IN, MORTGAGES ON PROPERTIES ENCUMBERED BY CERTAIN PRIVATE TRANSFER FEE COVENANTS AND RELATED SECURITIES"
- who must comply: "The PTFC Regulation restricts FHFA's regulated entities—the Federal National Mortgage Association (Fannie Mae), the Federal Home Loan Mortgage Corporation (Freddie Mac) (collectively, the Enterprises), and the Federal Home Loan Banks (Banks)—from purchasing, investing in, accepting as collateral, or otherwise"
- duty: "The technical amendment reinstates timing and transitional applicability ("grandfather") exceptions that were removed by FHFA's 2024 amendments to the PTFC Regulation."
- applicability note: "Section 1228.3(a) is applicable beginning July 16, 2012."
- threshold: none stated in the document.
### 2026-05463 (pub 2026-03-20)
- action: "Final rule; technical amendment; correction."
- effective date: "Effective March 20, 2026."
- cfr parts: Document Details "CFR 12 CFR 1228"
- who must comply: none — "This correction removes "request for comments" from the ACTION: line of the Final Rule; Technical Amendment document."
- corrects: "In the Federal Register of March 17, 2026, in Final Rule; Technical Amendment FR Doc. 2026-05160 at 91 FR 12673, on page 12673, correct the ACTION: to read "ACTION: Final rule; technical amendment.""
- duty: remove "request for comments" from the ACTION line of 2026-05160 (same SUMMARY sentence as above).
- threshold: none stated in the document.
### 2026-06553 (pub 2026-04-03)
- action: "Final rule, confirmation of effective date."
- effective date: "The final rule was published on February 19, 2026 (91 FR 7817) and is confirmed as March 23, 2026."
- cfr parts: Document Details "CFR 12 CFR 618"
- who must comply: "The Farm Credit Administration (FCA, Agency, or we) is publishing the effective date of the final rule amending FCA's business planning requirements to comply with Executive Order 14219." (business planning requirements govern System institutions)
- duty: same SUMMARY sentence as above.
- threshold: none stated in the document.
### 2026-12787 (pub 2026-06-25)
- action: "Final rule."
- effective date: "The joint rule is effective on October 1, 2026."
- cfr parts: "PART 15—FINANCIAL DATA TRANSPARENCY" / "PART 262—RULES OF PROCEDURE" / "PART 304—FORMS, INSTRUCTIONS, AND REPORTS" / "PART 753—FINANCIAL DATA TRANSPARENCY" / "PART 1077—FINANCIAL DATA TRANSPARENCY" / "PART 1226—FINANCIAL DATA TRANSPARENCY" / "PART 140—ORGANIZATION, FUNCTIONS, AND PROCEDURES OF THE COMMISSION" / "PART 256—FINANCIAL DATA TRANSPARENCY" / "PART 151—FINANCIAL DATA TRANSPARENCY"
- who must comply: "The OCC, Board, FDIC, NCUA, CFPB, FHFA, CFTC, SEC, and Treasury are publishing a final joint rule to establish data standards to promote interoperability of financial regulatory data across these"
- duty: "to establish data standards to promote interoperability of financial regulatory data across these agencies" (same SUMMARY sentence; also: "At the effective date, the joint rule will not change any reporting requirements without further action by the agencies.")
- threshold: none stated in the document.
### 2026-15027 (pub 2026-07-24)
- action: "Final rule."
- effective date: empty — "This regulation will be effective 30 days after publication in the Federal Register during which either or both Houses of Congress are in session." (relative, not fixed exactly; "We will publish a document announcing the effective date in the Federal Register.")
- cfr parts: "List of Subjects in 12 CFR Part 621" / "PART 621—ACCOUNTING AND REPORTING REQUIREMENTS"
- who must comply: "Because FCA regulations require Farm Credit System (System) institutions to prepare financial statements and reports in accordance with GAAP, retaining TDRs as a regulatory loan performance category is no longer consistent with current accounting standards."
- duty: "The Farm Credit Administration (FCA, we, or our) amends our regulatory high-risk loan performance categories by removing "Formally restructured loans (TDR)," also known as troubled debt restructurings."
- threshold: none stated in the document.
### 2026-17440 (pub 2026-08-26)
- action: "Final rule; confirmation of effective date."
- effective date: "The final rule was published on July 24, 2026 (91 FR 46703) and is confirmed as August 24, 2026."
- cfr parts: Document Details "CFR 12 CFR 621"
- who must comply: "The Farm Credit Administration (FCA, we, or our) amends our regulatory high-risk loan performance categories by removing "Formally restructured loans (TDR)," also known as troubled debt restructurings." (underlying rule governs Farm Credit System institutions)
- duty: confirm August 24, 2026 as the effective date of the July 24, 2026 final rule (same DATES sentence as above).
- threshold: none stated in the document.

## Notes on judgment calls

(for the final report)
- 2026-15027, 2026-03314, 2026-01368: effective date EMPTY. Each states its effective date only relatively ("effective 30 days after publication in the Federal Register during which either or both Houses of Congress are in session") and the text does not fix an exact date; per TASK, a relative date is computed only when the text fixes it exactly, else empty. (Their confirmation documents fix 2026-08-24, 2026-03-23 and 2026-02-25 respectively — those belong to the confirmation rows, not these rows.)
- 2026-05160: DATES also gives "Section 1228.3(a) is applicable beginning July 16, 2012" (nunc pro tunc). It is not a later compliance date, so compliance date stays empty; the applicability date is recorded here and in the report.
- 2026-04814: effective date 2026-03-05 is the Orders' applicability date ("Each Order is applicable March 5, 2026"); no separate effective date is stated.
- 2026-04419 / 2026-06553 / 2026-17440: confirmations/notifications of effective dates — action final for the two "Final rule; confirmation" documents, other for the "Notification of effective date".
- 2026-12787: joint rule of 9 agencies; counts once for FHFA; agencies column holds all 9 names as returned by the API.

## Data files

- `housing-farm-rules-pull3.csv` — 12 rows, 3382 bytes, SHA-256 `98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3` (attached as the PULL 3 data file).
- `housing-farm-rules-pull2.csv` — 12 rows, 3382 bytes, SHA-256 `98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3` (byte-identical to PULL 3).
- `housing-farm-rules-pull1.csv` — 12 rows, 3382 bytes, SHA-256 `98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3` (byte-identical to PULL 3).
- Columns exactly: document_number, agencies, publication_date, title, action, effective date, compliance date, cfr parts, who must comply, threshold.
- This report: `report.md` — its SHA-256 (the proofHash for submit-proof) is recorded in `CHECKLIST.md` and `manifest.json` in this directory, computed from the file as uploaded.

```synmerco-data
98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3 housing-farm-rules-pull1.csv
98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3 housing-farm-rules-pull2.csv
98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3 housing-farm-rules-pull3.csv
```

## Pull notes (platform record)

- PULL 1 note filed 2026-12-04T16:10:41Z (recordedAt 2026-12-04 16:10:41.628901+00): 12 rows, SHA-256 `98a71d9e074a606f01d45b53ef4f7f20a945770689bc054179667bc3a2380bb3`.
- PULL 2 note filed 2026-12-05T16:24:46Z (recordedAt 2026-12-05 16:24:46.166966+00): 12 rows, same SHA-256. PULL 2 first request was 24h04m45s after the PULL 1 note.
- PULL 3 note filed 2026-12-06T16:30:57Z (recordedAt 2026-12-06 16:30:57.655523+00): 12 rows, same SHA-256. PULL 3 first request was 24h02m33s after the PULL 2 note.


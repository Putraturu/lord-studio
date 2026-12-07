# DOT engineering services recompete pipeline — NAICS 541330, contracts ending in the next 18 months

**REVISION 1 (of 3) — resubmission.** All three timed pulls are complete. Every headline figure below was recomputed from the PULL 1 CSV bytes, as the TASK requires ("Build from pull 1"); the Changes sections are unchanged from the first submission.

## Job

- Escrow: `esc_fc29c993c7b14cbaafdaeea9`
- Seller: Lord Sec — `did:pkh:eip155:8453:0xA49f87d9dDfe834e5BAB0d38E746E46F32271c02`
- Buyer: `did:pkh:eip155:8453:0x0bAfe4Fa5078c16843950aE4a6516e54402c0ff7`
- Bid: $2.80 (source bid 138704); platform fee $0.09; net to seller $2.71
- Awarded: 2026-12-04T16:28:01Z. Earliest submit: 2026-12-06T16:28:01Z. Deliver by: 2026-12-09T00:28:01Z.
- Source: USAspending `POST /api/v2/search/spending_by_award/`, no key. Contract award types A, B, C, D; NAICS 541330 (Engineering Services); awarding toptier agency Department of Transportation; action dates 2021-10-01 through the pull date; fields: Award ID, Recipient Name, Award Amount, Total Outlays, Start Date, End Date, Awarding Sub Agency, Description, generated_internal_id. Limit 100 per page, sorted by Award Amount descending, pages followed with the page metadata (hasNext) until all results are held.
- Deliverables: this report (D1, `report-v2.md`), `recompete-dot-pull1.csv` (D2), `recompete-dot-pull2.csv` (D3) and `recompete-dot-pull3.csv` (D4).

## Summary

The recompete pipeline on 2026-12-04 holds 797 Department of Transportation engineering-services contracts (NAICS 541330) ending between 2026-12-04 and 2028-06-04, worth $3,884,008,585.26. The Federal Aviation Administration holds $3,389,353,779.81 of it — 87.26% of pipeline value. 436 awards worth $1,903,893,938.24 (49.02%) end within 6 months. NOBLIS, INC. is the largest incumbent at $820,789,956.13 across 33 awards. All pipeline figures below are built from PULL 1, as the TASK requires; later pulls are compared in the Changes sections below.

## Method

Each pull ran on a GitHub Actions runner (POSTs to api.usaspending.gov stall from the seller's VM; the pull script is `pull1.py` in this directory, re-dispatched with only the pull date changed). The NAICS name (Engineering Services) and the toptier agency spelling (Department of Transportation) were verified against `/api/v2/references/naics/541330/` and `/api/v2/references/toptier_agencies/` before PULL 1. One POST per page, limit 100, sorted by Award Amount descending, following hasNext until false; 42 pages, 4,122 results held in PULL 3. The pipeline is every award whose End Date falls in the 18-month window after the pull date. Months left is whole calendar months from the pull date to End Date, rounded down. All figures are 2 decimals, half away from zero, from unrounded values; ties: earliest date, then key (internal id).

## Pipeline (PULL 1)

- Rows: 797. Window: End Date in (2026-12-04, 2028-06-04]. Actual End Date range in the CSV: 2026-12-05 to 2028-05-31.
- Total pipeline value: $3,884,008,585.26 (sum of Award Amount over the 797 rows; the sub-agency and fiscal-quarter totals below sum to the same figure).
- Sorted by End Date, then Award ID. Key column: internal id (the result's generated_internal_id).
- Basis (A3): every figure in the Pipeline, Totals by sub agency, Totals by fiscal quarter, Months-left share, Top 15 incumbents and Incumbents with 3+ awards sections below is recomputed from `recompete-dot-pull1.csv` (797 rows, SHA-256 `aa353614bf2a489130927896d0153e7cc267218ff8b164acf2b25bec509c3d33`), as the TASK requires ("Build from pull 1").

## Totals by sub agency (PULL 1)

| Awarding Sub Agency | Awards | Award Amount ($) |
|---|---:|---:|
| Federal Aviation Administration | 390 | 3,389,353,779.81 |
| Federal Highway Administration | 314 | 265,560,569.10 |
| Federal Railroad Administration | 16 | 98,726,586.11 |
| National Highway Traffic Safety Administration | 6 | 64,559,839.31 |
| Immediate Office of the Secretary of Transportation | 44 | 45,801,655.87 |
| Maritime Administration | 12 | 7,439,092.07 |
| Federal Transit Administration | 9 | 6,970,632.73 |
| Federal Motor Carrier Safety Administration | 4 | 3,378,328.61 |
| Saint Lawrence Seaway Development Corporation | 1 | 1,362,290.30 |
| Pipeline and Hazardous Materials Safety Administration | 1 | 855,811.35 |
| **Total** | **797** | **3,884,008,585.26** |

## Totals by federal fiscal quarter of End Date (PULL 1)

| Fiscal quarter | Awards | Award Amount ($) |
|---|---:|---:|
| FY2027-Q1 | 104 | 99,368,312.81 |
| FY2027-Q2 | 230 | 1,605,861,079.41 |
| FY2027-Q3 | 149 | 364,910,249.58 |
| FY2027-Q4 | 167 | 819,866,884.91 |
| FY2028-Q1 | 120 | 967,641,174.87 |
| FY2028-Q2 | 18 | 16,559,650.58 |
| FY2028-Q3 | 9 | 9,801,233.10 |
| **Total** | **797** | **3,884,008,585.26** |

## Months-left share (PULL 1)

Pipeline value with months left under 6: $1,903,893,938.24 across 436 awards — 49.02% of $3,884,008,585.26.

## Top 15 incumbents by pipeline value (ties: name)

| Incumbent | Awards | Pipeline value ($) |
|---|---:|---:|
| NOBLIS, INC. | 33 | 820,789,956.13 |
| LEIDOS INNOVATIONS GLOBAL, INC. | 1 | 504,266,388.52 |
| LS TECHNOLOGIES LLC | 34 | 332,201,570.61 |
| ADVANCED MANAGEMENT TECHNOLOGY, INC. | 17 | 326,703,314.50 |
| VERACITY ENGINEERING LLC | 28 | 237,537,377.24 |
| OASIS SYSTEMS, LLC | 32 | 210,392,518.21 |
| REGULUS GROUP, LLC | 16 | 137,234,725.11 |
| ENSCO INC | 1 | 75,635,687.92 |
| SCIENCE APPLICATIONS INTERNATIONAL CORPORATION | 29 | 74,250,639.38 |
| CAVAN SOLUTIONS INC | 14 | 70,587,071.89 |
| CSSI, LLC | 4 | 67,606,249.84 |
| ASRC FEDERAL ADVANCED RESEARCH, LLC | 18 | 61,584,521.02 |
| EVANS INCORPORATED | 8 | 59,726,976.97 |
| ADVANCED SCIENCES AND TECHNOLOGIES, LLC | 6 | 40,575,536.30 |
| ATAC | 6 | 40,558,312.19 |

## Incumbents with 3 or more pipeline awards (58 incumbents)

| Incumbent | Awards | Pipeline value ($) |
|---|---:|---:|
| NOBLIS, INC. | 33 | 820,789,956.13 |
| LS TECHNOLOGIES LLC | 34 | 332,201,570.61 |
| ADVANCED MANAGEMENT TECHNOLOGY, INC. | 17 | 326,703,314.50 |
| VERACITY ENGINEERING LLC | 28 | 237,537,377.24 |
| OASIS SYSTEMS, LLC | 32 | 210,392,518.21 |
| REGULUS GROUP, LLC | 16 | 137,234,725.11 |
| SCIENCE APPLICATIONS INTERNATIONAL CORPORATION | 29 | 74,250,639.38 |
| CAVAN SOLUTIONS INC | 14 | 70,587,071.89 |
| CSSI, LLC | 4 | 67,606,249.84 |
| ASRC FEDERAL ADVANCED RESEARCH, LLC | 18 | 61,584,521.02 |
| EVANS INCORPORATED | 8 | 59,726,976.97 |
| ADVANCED SCIENCES AND TECHNOLOGIES, LLC | 6 | 40,575,536.30 |
| ATAC | 6 | 40,558,312.19 |
| A3 TECHNOLOGY INC | 13 | 35,660,824.37 |
| JACOBS ENGINEERING GROUP INC. | 41 | 33,822,599.60 |
| WERIS, INC | 4 | 33,817,254.25 |
| BOOZ ALLEN HAMILTON INC | 25 | 27,203,605.81 |
| CONSTELLATION AVIATION SOLUTIONS, LLC | 3 | 26,055,354.03 |
| ROCKSOL CONSULTING GROUP, INC. | 32 | 21,628,703.57 |
| ATKINSREALIS USA INC | 17 | 21,155,787.80 |
| GENERAL DYNAMICS INFORMATION TECHNOLOGY, INC. | 12 | 17,356,234.42 |
| KBR WYLE SERVICES, LLC | 29 | 17,068,289.02 |
| WSP USA INC. | 13 | 16,826,150.79 |
| CONCEPT SOLUTIONS LLC | 3 | 14,279,173.55 |
| GUIDEHOUSE INC. | 3 | 12,732,021.32 |
| QUINN CONSULTING SERVICES INCORPORATED | 7 | 11,022,154.45 |
| HDR ENGINEERING, INC. | 30 | 10,973,136.00 |
| AECOM TECHNICAL SERVICES, INC. | 9 | 10,678,523.97 |
| DJ&A, P.C. | 30 | 10,612,331.74 |
| OBJECTIVE AREA SOLUTIONS, LLC | 4 | 9,835,564.68 |
| NIRA INC | 3 | 9,600,247.20 |
| THE MITRE CORPORATION | 5 | 8,477,108.00 |
| WSP USA INC | 5 | 7,590,044.57 |
| PROTECTION ENGINEERS, L.L.C. | 3 | 6,986,994.39 |
| KIMLEY-HORN AND ASSOCIATES INC | 3 | 6,565,901.24 |
| JOHNSON, MIRMIRAN & THOMPSON, INC. | 8 | 6,441,163.30 |
| DAVID EVANS AND ASSOCIATES, INC. | 8 | 6,415,528.64 |
| YEH AND ASSOCIATES, INC | 3 | 5,065,450.40 |
| PROHNS LLC | 6 | 4,943,195.63 |
| STANTEC-VOLKERT-JMT A JV | 5 | 4,646,595.46 |
| SOUTHWEST RESEARCH INSTITUTE | 3 | 4,583,441.93 |
| ATKINSREALIS USA INC. | 22 | 4,384,596.27 |
| JD ROVOLUS LLC | 12 | 4,164,536.85 |
| ENGINEERING & SOFTWARE CONSULTANTS, LLC | 4 | 3,795,297.96 |
| ROBERT PECCIA & ASSOCIATES, INC. | 16 | 3,784,962.47 |
| ABSG CONSULTING INC | 5 | 3,710,825.97 |
| MARINE DESIGN & OPERATIONS INC | 6 | 2,922,167.31 |
| BASIC COMMERCE & INDUSTRIES INC | 5 | 2,582,031.31 |
| DOWL, LLC | 7 | 2,451,846.09 |
| JACOBS PROJECT MANAGEMENT CO | 3 | 2,403,877.25 |
| CDM SMITH INC. | 4 | 2,356,566.80 |
| APPLIED RESEARCH ASSOCIATES, INC. | 3 | 2,051,383.37 |
| CONSULTANT ENGINEERING INC | 3 | 1,901,545.56 |
| CONCORDANT LLC | 4 | 1,445,700.00 |
| SENTRILLION CORPORATION | 3 | 871,979.89 |
| SHARMA & ASSOCIATES INC | 3 | 795,841.20 |
| GREENMAN-PEDERSEN, INC. | 3 | 772,684.96 |
| VOLKERT, INC. | 3 | 454,729.11 |

## Changes — PULL 2 vs PULL 1

New: 0. Gone: 1. Changed: 8. PULL 1 rows: 797. PULL 2 rows: 796. Check: 797 + 0 − 1 = 796.

### Gone (key only in PULL 1)

- `CONT_AWD_693KA824F00044_6920_693KA822D00026_6920` — award 693KA824F00044, A3 TECHNOLOGY INC, $8,623,000.00, ended 2026-12-05 (outside the shifted window).

### Changed (same key; a column after internal id differs)

All 8 changed rows differ only in months left — mechanical aging from the one-day pull-date shift. No award amount, date, recipient, sub agency or scope changed.

- `CONT_AWD_69056725F00034N_6925_69056721D000002_6925` (award 69056725F00034N, ROCKSOL CONSULTING GROUP, INC.) | months left: 1 → 0
- `CONT_AWD_69056726F00060N_6925_69056721D000005_6925` (award 69056726F00060N, PROHNS LLC) | months left: 1 → 0
- `CONT_AWD_693C7327F00003N_6925_693C7324D000004_6925` (award 693C7327F00003N, JOHNSON, MIRMIRAN & THOMPSON, INC.) | months left: 3 → 2
- `CONT_AWD_6913G626F60013N_6901_6913G626A900002_6901` (award 6913G626F60013N, KBR WYLE SERVICES, LLC) | months left: 6 → 5
- `CONT_AWD_693KA923F00104_6920_DTFAWA10A00216_6920` (award 693KA923F00104, SEMCON GROUP LLC) | months left: 6 → 5
- `CONT_AWD_693JJ626P000007_6930_-NONE-_-NONE-` (award 693JJ626P000007, SCHENDT ENGINEERING CORPORATION, INC.) | months left: 8 → 7
- `CONT_AWD_693KA824F00292_6920_693KA822D00020_6920` (award 693KA824F00292, VERACITY ENGINEERING LLC) | months left: 9 → 8
- `CONT_AWD_69056726F00100N_6925_69056726D000005_6925` (award 69056726F00100N, ROCKSOL CONSULTING GROUP, INC.) | months left: 13 → 12

## Changes — PULL 3 vs PULL 2

New: 1. Gone: 2. Changed: 31. PULL 2 rows: 796. PULL 3 rows: 795. Check: 796 + 1 − 2 = 795.

### New (key only in PULL 3)

- `CONT_AWD_692M1524F00002_6920_DTFAWA11A00046_6920` — award 692M1524F00002, DIAKON SOLUTIONS LLC, $11,608,759.58, ends 2027-11-30.

### Gone (key only in PULL 2)

- `CONT_AWD_692M1524F00022_6920_693KA822D00020_6920` — award 692M1524F00022, VERACITY ENGINEERING LLC, $6,854,711.54, ended 2026-12-06 (outside the shifted window).
- `CONT_AWD_693KA924F00029_6920_DTFAWA11A00154_6920` — award 693KA924F00029, DTIS, LLC, $2,375,788.86, ended 2026-12-06 (outside the shifted window).

### Changed (same key; a column after internal id differs)

9 award amounts increased (+$5,135,112.32 in total), 2 end dates extended, 22 months-left values moved (20 decremented by 1 through mechanical aging; the 2 end-date extensions moved months left 0 → 3 and 0 → 12). Arithmetic: −$9,230,500.40 (dropped) + $11,608,759.58 (added) + $5,135,112.32 (amount increases) = +$7,513,371.50, exactly the pipeline-value delta ($3,875,385,585.26 → $3,882,898,956.76).

- `CONT_AWD_693KA925F00042_6920_693KA925D00002_6920` (award 693KA925F00042, EVANS INCORPORATED) | award amount: $2,067,463.60 → $2,097,463.60
- `CONT_AWD_693KA925F00044_6920_693KA925D00002_6920` (award 693KA925F00044, EVANS INCORPORATED) | award amount: $6,027,074.22 → $6,137,074.22
- `CONT_AWD_6982AF26F00096N_6925_6982AF22D000002_6925` (award 6982AF26F00096N, HDR ENGINEERING, INC.) | award amount: $117,963.22 → $157,811.08
- `CONT_AWD_693KA923F00032_6920_693KA922D00009_6920` (award 693KA923F00032, BOOZ ALLEN HAMILTON INC) | months left: 2 → 1
- `CONT_AWD_6982AF26F00010N_6925_6982AF22D000003_6925` (award 6982AF26F00010N, JACOBS ENGINEERING GROUP INC.) | award amount: $560,348.53 → $570,391.49
- `CONT_AWD_6982AF26F00022N_6925_6982AF22D000003_6925` (award 6982AF26F00022N, JACOBS ENGINEERING GROUP INC.) | end date: 2026-12-09 → 2027-03-31; months left: 0 → 3
- `CONT_AWD_6973GH26F00764_6920_6973GH24D00038_6920` (award 6973GH26F00764, S&K MISSION SUPPORT, LLC) | award amount: $10,709,192.18 → $10,921,332.18
- `CONT_AWD_697DCK21F00445_6920_DTFASA17D00010_6920` (award 697DCK21F00445, BURNS & MCDONNELL ENGINEERING COMPANY, INC.) | award amount: $2,554,162.30 → $2,584,119.30
- `CONT_AWD_0002_6920_DTFAWA17D00013_6920` (award 0002, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_0003_6920_DTFAWA17D00013_6920` (award 0003, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_0004_6920_DTFAWA17D00013_6920` (award 0004, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_0006_6920_DTFAWA17D00013_6920` (award 0006, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_0009_6920_DTFAWA17D00013_6920` (award 0009, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_0010_6920_DTFAWA17D00013_6920` (award 0010, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_0011_6920_DTFAWA17D00013_6920` (award 0011, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_69319526F10029N_6955_69319522A000001_6955` (award 69319526F10029N, AECOM TECHNICAL SERVICES, INC.) | months left: 7 → 6
- `CONT_AWD_693KA818F00023_6920_DTFAWA17D00013_6920` (award 693KA818F00023, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA818F00027_6920_DTFAWA17D00013_6920` (award 693KA818F00027, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA818F00028_6920_DTFAWA17D00013_6920` (award 693KA818F00028, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA818F00152_6920_DTFAWA17D00013_6920` (award 693KA818F00152, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA819F00378_6920_DTFAWA17D00013_6920` (award 693KA819F00378, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA820F00310_6920_DTFAWA17D00013_6920` (award 693KA820F00310, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA820F00311_6920_DTFAWA17D00013_6920` (award 693KA820F00311, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA820F00313_6920_DTFAWA17D00013_6920` (award 693KA820F00313, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA821F00285_6920_DTFAWA17D00013_6920` (award 693KA821F00285, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA822F00325_6920_DTFAWA17D00013_6920` (award 693KA822F00325, ADVANCED MANAGEMENT TECHNOLOGY, INC.) | months left: 7 → 6
- `CONT_AWD_693KA921F00093_6920_693KA921D00003_6920` (award 693KA921F00093, SCIENCE APPLICATIONS INTERNATIONAL CORPORATION) | award amount: $4,633,758.37 → $4,783,758.37
- `CONT_AWD_693KA926F00001_6920_DTFAWA11A00251_6920` (award 693KA926F00001, ISA SOFTWARE LLC) | award amount: $2,081,087.89 → $2,281,581.39
- `CONT_AWD_693KA824F00046_6920_693KA822D00019_6920` (award 693KA824F00046, CAVAN SOLUTIONS INC) | months left: 12 → 11
- `CONT_AWD_693KA825F00053_6920_693KA822D00020_6920` (award 693KA825F00053, VERACITY ENGINEERING LLC) | end date: 2026-12-11 → 2027-12-11; months left: 0 → 12
- `CONT_AWD_693KA921F00065_6920_693KA921D00004_6920` (award 693KA921F00065, OASIS SYSTEMS, LLC) | award amount: $22,293,936.48 → $26,646,567.48

## PROOF

### Requests

1. GET `https://api.usaspending.gov/api/v2/references/naics/541330/` — NAICS 541330 = Engineering Services. Date header 2026-12-04 16:32:32 GMT (verified before PULL 1).
2. GET `https://api.usaspending.gov/api/v2/references/toptier_agencies/` — 111 agencies; Department of Transportation confirmed. Date header 2026-12-04 17:05:12 GMT (verified before PULL 1).
3. POST `https://api.usaspending.gov/api/v2/search/spending_by_award/` — bodies below, one per pull (the `page` field increments per page; `end_date` is the pull date). First requests: PULL 1 2026-12-04T19:53:04Z, Date header `Fri, 04 Dec 2026 19:53:04 GMT`; PULL 2 2026-12-05T20:07:40Z, Date header `Sat, 05 Dec 2026 20:07:40 GMT`; PULL 3 2026-12-06T20:26:59Z, Date header `Sun, 06 Dec 2026 20:27:00 GMT`. All pages HTTP 200 in all three pulls.

```json
PULL 1 body, page 1 as sent (end_date 2026-12-04): {"filters":{"award_type_codes":["A","B","C","D"],"naics_codes":["541330"],"agencies":[{"type":"awarding","tier":"toptier","name":"Department of Transportation"}],"time_period":[{"start_date":"2021-10-01","end_date":"2026-12-04"}]},"fields":["Award ID","Recipient Name","Award Amount","Total Outlays","Start Date","End Date","Awarding Sub Agency","Description","generated_internal_id"],"limit":100,"sort":"Award Amount","order":"desc","subawards":false,"page":1}
PULL 2 body, page 1 as sent (end_date 2026-12-05): {"filters":{"award_type_codes":["A","B","C","D"],"naics_codes":["541330"],"agencies":[{"type":"awarding","tier":"toptier","name":"Department of Transportation"}],"time_period":[{"start_date":"2021-10-01","end_date":"2026-12-05"}]},"fields":["Award ID","Recipient Name","Award Amount","Total Outlays","Start Date","End Date","Awarding Sub Agency","Description","generated_internal_id"],"limit":100,"sort":"Award Amount","order":"desc","subawards":false,"page":1}
PULL 3 body, page 1 as sent (end_date 2026-12-06): {"filters":{"award_type_codes":["A","B","C","D"],"naics_codes":["541330"],"agencies":[{"type":"awarding","tier":"toptier","name":"Department of Transportation"}],"time_period":[{"start_date":"2021-10-01","end_date":"2026-12-06"}]},"fields":["Award ID","Recipient Name","Award Amount","Total Outlays","Start Date","End Date","Awarding Sub Agency","Description","generated_internal_id"],"limit":100,"sort":"Award Amount","order":"desc","subawards":false,"page":1}
```

Pages 2–42 of each pull use the identical body with only the `"page"` field changed (page 2, …, page 42); the request UTC time of every page is in the page-metadata tables below. A literal print of all 126 bodies would be 58,086 characters (one minified body is 461 characters), so the bodies are given once per pull in this compact form — every page's body is fully determined by its pull's body above plus its page number.

### Page metadata — PULL 3 (42 pages, 4,122 results held)

One line per page: page, request UTC, response Date header, hasNext, last_record_unique_id, last_record_sort_value, rows received. Pages 1–41 hold 100 rows each; page 42 holds 22 rows; 4,122 total.

```
page 1: 2026-12-06T20:26:59Z Date: Sun, 06 Dec 2026 20:27:00 GMT hasNext=true last_record_unique_id=124555583 last_record_sort_value=1974590501 rows=100
page 2: 2026-12-06T20:27:00Z Date: Sun, 06 Dec 2026 20:27:00 GMT hasNext=true last_record_unique_id=124592250 last_record_sort_value=1092133218 rows=100
page 3: 2026-12-06T20:27:00Z Date: Sun, 06 Dec 2026 20:27:00 GMT hasNext=true last_record_unique_id=104005333 last_record_sort_value=760970117 rows=100
page 4: 2026-12-06T20:27:01Z Date: Sun, 06 Dec 2026 20:27:01 GMT hasNext=true last_record_unique_id=124564005 last_record_sort_value=566363903 rows=100
page 5: 2026-12-06T20:27:01Z Date: Sun, 06 Dec 2026 20:27:01 GMT hasNext=true last_record_unique_id=124530930 last_record_sort_value=449719348 rows=100
page 6: 2026-12-06T20:27:01Z Date: Sun, 06 Dec 2026 20:27:02 GMT hasNext=true last_record_unique_id=124562291 last_record_sort_value=371137267 rows=100
page 7: 2026-12-06T20:27:02Z Date: Sun, 06 Dec 2026 20:27:02 GMT hasNext=true last_record_unique_id=130609909 last_record_sort_value=291724982 rows=100
page 8: 2026-12-06T20:27:02Z Date: Sun, 06 Dec 2026 20:27:03 GMT hasNext=true last_record_unique_id=124536992 last_record_sort_value=233603793 rows=100
page 9: 2026-12-06T20:27:03Z Date: Sun, 06 Dec 2026 20:27:03 GMT hasNext=true last_record_unique_id=124562343 last_record_sort_value=194808718 rows=100
page 10: 2026-12-06T20:27:03Z Date: Sun, 06 Dec 2026 20:27:03 GMT hasNext=true last_record_unique_id=124554352 last_record_sort_value=160507804 rows=100
page 11: 2026-12-06T20:27:03Z Date: Sun, 06 Dec 2026 20:27:04 GMT hasNext=true last_record_unique_id=105982377 last_record_sort_value=135404218 rows=100
page 12: 2026-12-06T20:27:04Z Date: Sun, 06 Dec 2026 20:27:04 GMT hasNext=true last_record_unique_id=124546891 last_record_sort_value=114357591 rows=100
page 13: 2026-12-06T20:27:04Z Date: Sun, 06 Dec 2026 20:27:04 GMT hasNext=true last_record_unique_id=124549972 last_record_sort_value=95473358 rows=100
page 14: 2026-12-06T20:27:04Z Date: Sun, 06 Dec 2026 20:27:05 GMT hasNext=true last_record_unique_id=104175748 last_record_sort_value=82770448 rows=100
page 15: 2026-12-06T20:27:05Z Date: Sun, 06 Dec 2026 20:27:05 GMT hasNext=true last_record_unique_id=124606328 last_record_sort_value=71469885 rows=100
page 16: 2026-12-06T20:27:05Z Date: Sun, 06 Dec 2026 20:27:05 GMT hasNext=true last_record_unique_id=124531428 last_record_sort_value=62300000 rows=100
page 17: 2026-12-06T20:27:05Z Date: Sun, 06 Dec 2026 20:27:06 GMT hasNext=true last_record_unique_id=124544847 last_record_sort_value=53646800 rows=100
page 18: 2026-12-06T20:27:06Z Date: Sun, 06 Dec 2026 20:27:06 GMT hasNext=true last_record_unique_id=124606510 last_record_sort_value=48040134 rows=100
page 19: 2026-12-06T20:27:06Z Date: Sun, 06 Dec 2026 20:27:06 GMT hasNext=true last_record_unique_id=105812491 last_record_sort_value=41828883 rows=100
page 20: 2026-12-06T20:27:06Z Date: Sun, 06 Dec 2026 20:27:07 GMT hasNext=true last_record_unique_id=124605808 last_record_sort_value=37583100 rows=100
page 21: 2026-12-06T20:27:07Z Date: Sun, 06 Dec 2026 20:27:07 GMT hasNext=true last_record_unique_id=124546484 last_record_sort_value=33834139 rows=100
page 22: 2026-12-06T20:27:07Z Date: Sun, 06 Dec 2026 20:27:08 GMT hasNext=true last_record_unique_id=124546325 last_record_sort_value=30947664 rows=100
page 23: 2026-12-06T20:27:08Z Date: Sun, 06 Dec 2026 20:27:08 GMT hasNext=true last_record_unique_id=124527157 last_record_sort_value=27854526 rows=100
page 24: 2026-12-06T20:27:08Z Date: Sun, 06 Dec 2026 20:27:08 GMT hasNext=true last_record_unique_id=124552745 last_record_sort_value=25000000 rows=100
page 25: 2026-12-06T20:27:09Z Date: Sun, 06 Dec 2026 20:27:09 GMT hasNext=true last_record_unique_id=124527865 last_record_sort_value=22902281 rows=100
page 26: 2026-12-06T20:27:09Z Date: Sun, 06 Dec 2026 20:27:09 GMT hasNext=true last_record_unique_id=124527869 last_record_sort_value=20456856 rows=100
page 27: 2026-12-06T20:27:09Z Date: Sun, 06 Dec 2026 20:27:10 GMT hasNext=true last_record_unique_id=124527280 last_record_sort_value=18354459 rows=100
page 28: 2026-12-06T20:27:10Z Date: Sun, 06 Dec 2026 20:27:10 GMT hasNext=true last_record_unique_id=104175708 last_record_sort_value=16498375 rows=100
page 29: 2026-12-06T20:27:10Z Date: Sun, 06 Dec 2026 20:27:11 GMT hasNext=true last_record_unique_id=124527745 last_record_sort_value=14662539 rows=100
page 30: 2026-12-06T20:27:11Z Date: Sun, 06 Dec 2026 20:27:11 GMT hasNext=true last_record_unique_id=124527364 last_record_sort_value=12961125 rows=100
page 31: 2026-12-06T20:27:11Z Date: Sun, 06 Dec 2026 20:27:11 GMT hasNext=true last_record_unique_id=124546614 last_record_sort_value=11423940 rows=100
page 32: 2026-12-06T20:27:11Z Date: Sun, 06 Dec 2026 20:27:12 GMT hasNext=true last_record_unique_id=124563879 last_record_sort_value=9951550 rows=100
page 33: 2026-12-06T20:27:12Z Date: Sun, 06 Dec 2026 20:27:12 GMT hasNext=true last_record_unique_id=124527295 last_record_sort_value=8594141 rows=100
page 34: 2026-12-06T20:27:12Z Date: Sun, 06 Dec 2026 20:27:12 GMT hasNext=true last_record_unique_id=124546275 last_record_sort_value=7334666 rows=100
page 35: 2026-12-06T20:27:13Z Date: Sun, 06 Dec 2026 20:27:13 GMT hasNext=true last_record_unique_id=124527634 last_record_sort_value=6031123 rows=100
page 36: 2026-12-06T20:27:13Z Date: Sun, 06 Dec 2026 20:27:13 GMT hasNext=true last_record_unique_id=113038967 last_record_sort_value=4900521 rows=100
page 37: 2026-12-06T20:27:13Z Date: Sun, 06 Dec 2026 20:27:14 GMT hasNext=true last_record_unique_id=124605642 last_record_sort_value=3741015 rows=100
page 38: 2026-12-06T20:27:14Z Date: Sun, 06 Dec 2026 20:27:14 GMT hasNext=true last_record_unique_id=124527251 last_record_sort_value=2934812 rows=100
page 39: 2026-12-06T20:27:14Z Date: Sun, 06 Dec 2026 20:27:14 GMT hasNext=true last_record_unique_id=124563469 last_record_sort_value=1977096 rows=100
page 40: 2026-12-06T20:27:14Z Date: Sun, 06 Dec 2026 20:27:15 GMT hasNext=true last_record_unique_id=124606835 last_record_sort_value=1000000 rows=100
page 41: 2026-12-06T20:27:15Z Date: Sun, 06 Dec 2026 20:27:15 GMT hasNext=true last_record_unique_id=124549744 last_record_sort_value=0 rows=100
page 42: 2026-12-06T20:27:15Z Date: Sun, 06 Dec 2026 20:27:15 GMT hasNext=false last_record_unique_id=None last_record_sort_value=None rows=22
```

### Page metadata — PULL 1 (42 pages, 4,121 results held)

One line per page: page, request UTC, response Date header, hasNext, last_record_unique_id, last_record_sort_value, rows received. First request 2026-12-04T19:53:04Z, Date header `Fri, 04 Dec 2026 19:53:04 GMT`. Pages 1–41 hold 100 rows each; page 42 holds 21 rows; 4,121 total.

```
page 1: 2026-12-04T19:53:04Z Date: Fri, 04 Dec 2026 19:53:04 GMT hasNext=true last_record_unique_id=291052393 last_record_sort_value=1974590501 rows=100
page 2: 2026-12-04T19:53:04Z Date: Fri, 04 Dec 2026 19:53:05 GMT hasNext=true last_record_unique_id=291055944 last_record_sort_value=1071367399 rows=100
page 3: 2026-12-04T19:53:05Z Date: Fri, 04 Dec 2026 19:53:05 GMT hasNext=true last_record_unique_id=272003403 last_record_sort_value=760970117 rows=100
page 4: 2026-12-04T19:53:05Z Date: Fri, 04 Dec 2026 19:53:05 GMT hasNext=true last_record_unique_id=291060117 last_record_sort_value=566363903 rows=100
page 5: 2026-12-04T19:53:05Z Date: Fri, 04 Dec 2026 19:53:06 GMT hasNext=true last_record_unique_id=291029448 last_record_sort_value=449719348 rows=100
page 6: 2026-12-04T19:53:06Z Date: Fri, 04 Dec 2026 19:53:06 GMT hasNext=true last_record_unique_id=291058403 last_record_sort_value=371137267 rows=100
page 7: 2026-12-04T19:53:06Z Date: Fri, 04 Dec 2026 19:53:07 GMT hasNext=true last_record_unique_id=297062948 last_record_sort_value=291724982 rows=100
page 8: 2026-12-04T19:53:07Z Date: Fri, 04 Dec 2026 19:53:07 GMT hasNext=true last_record_unique_id=291035169 last_record_sort_value=233603793 rows=100
page 9: 2026-12-04T19:53:07Z Date: Fri, 04 Dec 2026 19:53:07 GMT hasNext=true last_record_unique_id=291058455 last_record_sort_value=194808718 rows=100
page 10: 2026-12-04T19:53:07Z Date: Fri, 04 Dec 2026 19:53:08 GMT hasNext=true last_record_unique_id=291051242 last_record_sort_value=160507804 rows=100
page 11: 2026-12-04T19:53:08Z Date: Fri, 04 Dec 2026 19:53:08 GMT hasNext=true last_record_unique_id=273978823 last_record_sort_value=135404218 rows=100
page 12: 2026-12-04T19:53:08Z Date: Fri, 04 Dec 2026 19:53:08 GMT hasNext=true last_record_unique_id=356874840 last_record_sort_value=114357591 rows=100
page 13: 2026-12-04T19:53:08Z Date: Fri, 04 Dec 2026 19:53:09 GMT hasNext=true last_record_unique_id=291051040 last_record_sort_value=95452324 rows=100
page 14: 2026-12-04T19:53:09Z Date: Fri, 04 Dec 2026 19:53:09 GMT hasNext=true last_record_unique_id=272533077 last_record_sort_value=82471825 rows=100
page 15: 2026-12-04T19:53:09Z Date: Fri, 04 Dec 2026 19:53:09 GMT hasNext=true last_record_unique_id=291097420 last_record_sort_value=71407159 rows=100
page 16: 2026-12-04T19:53:09Z Date: Fri, 04 Dec 2026 19:53:10 GMT hasNext=true last_record_unique_id=291029621 last_record_sort_value=62219076 rows=100
page 17: 2026-12-04T19:53:10Z Date: Fri, 04 Dec 2026 19:53:10 GMT hasNext=true last_record_unique_id=291047775 last_record_sort_value=53600000 rows=100
page 18: 2026-12-04T19:53:10Z Date: Fri, 04 Dec 2026 19:53:10 GMT hasNext=true last_record_unique_id=291037031 last_record_sort_value=48005702 rows=100
page 19: 2026-12-04T19:53:11Z Date: Fri, 04 Dec 2026 19:53:11 GMT hasNext=true last_record_unique_id=291025957 last_record_sort_value=41711091 rows=100
page 20: 2026-12-04T19:53:11Z Date: Fri, 04 Dec 2026 19:53:11 GMT hasNext=true last_record_unique_id=291049475 last_record_sort_value=37497011 rows=100
page 21: 2026-12-04T19:53:11Z Date: Fri, 04 Dec 2026 19:53:12 GMT hasNext=true last_record_unique_id=357372629 last_record_sort_value=33823760 rows=100
page 22: 2026-12-04T19:53:12Z Date: Fri, 04 Dec 2026 19:53:12 GMT hasNext=true last_record_unique_id=357372628 last_record_sort_value=30836593 rows=100
page 23: 2026-12-04T19:53:12Z Date: Fri, 04 Dec 2026 19:53:12 GMT hasNext=true last_record_unique_id=359713203 last_record_sort_value=27804461 rows=100
page 24: 2026-12-04T19:53:12Z Date: Fri, 04 Dec 2026 19:53:13 GMT hasNext=true last_record_unique_id=291058836 last_record_sort_value=25000000 rows=100
page 25: 2026-12-04T19:53:13Z Date: Fri, 04 Dec 2026 19:53:13 GMT hasNext=true last_record_unique_id=291048485 last_record_sort_value=22889493 rows=100
page 26: 2026-12-04T19:53:13Z Date: Fri, 04 Dec 2026 19:53:14 GMT hasNext=true last_record_unique_id=291043939 last_record_sort_value=20437939 rows=100
page 27: 2026-12-04T19:53:14Z Date: Fri, 04 Dec 2026 19:53:14 GMT hasNext=true last_record_unique_id=297054369 last_record_sort_value=18294567 rows=100
page 28: 2026-12-04T19:53:14Z Date: Fri, 04 Dec 2026 19:53:14 GMT hasNext=true last_record_unique_id=291051389 last_record_sort_value=16487581 rows=100
page 29: 2026-12-04T19:53:15Z Date: Fri, 04 Dec 2026 19:53:15 GMT hasNext=true last_record_unique_id=291097659 last_record_sort_value=14627715 rows=100
page 30: 2026-12-04T19:53:15Z Date: Fri, 04 Dec 2026 19:53:15 GMT hasNext=true last_record_unique_id=291101427 last_record_sort_value=12934908 rows=100
page 31: 2026-12-04T19:53:15Z Date: Fri, 04 Dec 2026 19:53:16 GMT hasNext=true last_record_unique_id=291043531 last_record_sort_value=11417813 rows=100
page 32: 2026-12-04T19:53:16Z Date: Fri, 04 Dec 2026 19:53:16 GMT hasNext=true last_record_unique_id=291058443 last_record_sort_value=9943832 rows=100
page 33: 2026-12-04T19:53:16Z Date: Fri, 04 Dec 2026 19:53:16 GMT hasNext=true last_record_unique_id=273378670 last_record_sort_value=8587654 rows=100
page 34: 2026-12-04T19:53:16Z Date: Fri, 04 Dec 2026 19:53:17 GMT hasNext=true last_record_unique_id=291098155 last_record_sort_value=7328364 rows=100
page 35: 2026-12-04T19:53:17Z Date: Fri, 04 Dec 2026 19:53:17 GMT hasNext=true last_record_unique_id=291098417 last_record_sort_value=6025358 rows=100
page 36: 2026-12-04T19:53:17Z Date: Fri, 04 Dec 2026 19:53:17 GMT hasNext=true last_record_unique_id=291084632 last_record_sort_value=4898510 rows=100
page 37: 2026-12-04T19:53:17Z Date: Fri, 04 Dec 2026 19:53:18 GMT hasNext=true last_record_unique_id=291097944 last_record_sort_value=3719322 rows=100
page 38: 2026-12-04T19:53:18Z Date: Fri, 04 Dec 2026 19:53:18 GMT hasNext=true last_record_unique_id=273865174 last_record_sort_value=2923700 rows=100
page 39: 2026-12-04T19:53:18Z Date: Fri, 04 Dec 2026 19:53:19 GMT hasNext=true last_record_unique_id=291026129 last_record_sort_value=1944100 rows=100
page 40: 2026-12-04T19:53:19Z Date: Fri, 04 Dec 2026 19:53:19 GMT hasNext=true last_record_unique_id=361595090 last_record_sort_value=1000000 rows=100
page 41: 2026-12-04T19:53:19Z Date: Fri, 04 Dec 2026 19:53:19 GMT hasNext=true last_record_unique_id=291046871 last_record_sort_value=0 rows=100
page 42: 2026-12-04T19:53:19Z Date: Fri, 04 Dec 2026 19:53:20 GMT hasNext=false last_record_unique_id=None last_record_sort_value=None rows=21
```

### Page metadata — PULL 2 (42 pages, 4,121 results held)

One line per page: page, request UTC, response Date header, hasNext, last_record_unique_id, last_record_sort_value, rows received. First request 2026-12-05T20:07:40Z, Date header `Sat, 05 Dec 2026 20:07:40 GMT`. Pages 1–41 hold 100 rows each; page 42 holds 21 rows; 4,121 total.

```
page 1: 2026-12-05T20:07:40Z Date: Sat, 05 Dec 2026 20:07:40 GMT hasNext=true last_record_unique_id=291052393 last_record_sort_value=1974590501 rows=100
page 2: 2026-12-05T20:07:40Z Date: Sat, 05 Dec 2026 20:07:41 GMT hasNext=true last_record_unique_id=291055944 last_record_sort_value=1071367399 rows=100
page 3: 2026-12-05T20:07:41Z Date: Sat, 05 Dec 2026 20:07:41 GMT hasNext=true last_record_unique_id=272003403 last_record_sort_value=760970117 rows=100
page 4: 2026-12-05T20:07:42Z Date: Sat, 05 Dec 2026 20:07:42 GMT hasNext=true last_record_unique_id=291060117 last_record_sort_value=566363903 rows=100
page 5: 2026-12-05T20:07:42Z Date: Sat, 05 Dec 2026 20:07:43 GMT hasNext=true last_record_unique_id=291029448 last_record_sort_value=449719348 rows=100
page 6: 2026-12-05T20:07:43Z Date: Sat, 05 Dec 2026 20:07:43 GMT hasNext=true last_record_unique_id=291058403 last_record_sort_value=371137267 rows=100
page 7: 2026-12-05T20:07:43Z Date: Sat, 05 Dec 2026 20:07:44 GMT hasNext=true last_record_unique_id=297062948 last_record_sort_value=291724982 rows=100
page 8: 2026-12-05T20:07:44Z Date: Sat, 05 Dec 2026 20:07:44 GMT hasNext=true last_record_unique_id=291035169 last_record_sort_value=233603793 rows=100
page 9: 2026-12-05T20:07:44Z Date: Sat, 05 Dec 2026 20:07:45 GMT hasNext=true last_record_unique_id=291058455 last_record_sort_value=194808718 rows=100
page 10: 2026-12-05T20:07:45Z Date: Sat, 05 Dec 2026 20:07:45 GMT hasNext=true last_record_unique_id=291051242 last_record_sort_value=160507804 rows=100
page 11: 2026-12-05T20:07:45Z Date: Sat, 05 Dec 2026 20:07:46 GMT hasNext=true last_record_unique_id=273978823 last_record_sort_value=135404218 rows=100
page 12: 2026-12-05T20:07:46Z Date: Sat, 05 Dec 2026 20:07:47 GMT hasNext=true last_record_unique_id=356874840 last_record_sort_value=114357591 rows=100
page 13: 2026-12-05T20:07:47Z Date: Sat, 05 Dec 2026 20:07:47 GMT hasNext=true last_record_unique_id=291051040 last_record_sort_value=95452324 rows=100
page 14: 2026-12-05T20:07:47Z Date: Sat, 05 Dec 2026 20:07:48 GMT hasNext=true last_record_unique_id=272533077 last_record_sort_value=82471825 rows=100
page 15: 2026-12-05T20:07:48Z Date: Sat, 05 Dec 2026 20:07:48 GMT hasNext=true last_record_unique_id=291097420 last_record_sort_value=71407159 rows=100
page 16: 2026-12-05T20:07:48Z Date: Sat, 05 Dec 2026 20:07:49 GMT hasNext=true last_record_unique_id=291029621 last_record_sort_value=62219076 rows=100
page 17: 2026-12-05T20:07:49Z Date: Sat, 05 Dec 2026 20:07:49 GMT hasNext=true last_record_unique_id=291047775 last_record_sort_value=53600000 rows=100
page 18: 2026-12-05T20:07:49Z Date: Sat, 05 Dec 2026 20:07:50 GMT hasNext=true last_record_unique_id=291037031 last_record_sort_value=48005702 rows=100
page 19: 2026-12-05T20:07:50Z Date: Sat, 05 Dec 2026 20:07:50 GMT hasNext=true last_record_unique_id=291025957 last_record_sort_value=41711091 rows=100
page 20: 2026-12-05T20:07:51Z Date: Sat, 05 Dec 2026 20:07:51 GMT hasNext=true last_record_unique_id=291049475 last_record_sort_value=37497011 rows=100
page 21: 2026-12-05T20:07:51Z Date: Sat, 05 Dec 2026 20:07:52 GMT hasNext=true last_record_unique_id=357372629 last_record_sort_value=33823760 rows=100
page 22: 2026-12-05T20:07:52Z Date: Sat, 05 Dec 2026 20:07:52 GMT hasNext=true last_record_unique_id=357372628 last_record_sort_value=30836593 rows=100
page 23: 2026-12-05T20:07:52Z Date: Sat, 05 Dec 2026 20:07:53 GMT hasNext=true last_record_unique_id=359713203 last_record_sort_value=27804461 rows=100
page 24: 2026-12-05T20:07:53Z Date: Sat, 05 Dec 2026 20:07:53 GMT hasNext=true last_record_unique_id=291058836 last_record_sort_value=25000000 rows=100
page 25: 2026-12-05T20:07:53Z Date: Sat, 05 Dec 2026 20:07:54 GMT hasNext=true last_record_unique_id=291048485 last_record_sort_value=22889493 rows=100
page 26: 2026-12-05T20:07:54Z Date: Sat, 05 Dec 2026 20:07:54 GMT hasNext=true last_record_unique_id=291043939 last_record_sort_value=20437939 rows=100
page 27: 2026-12-05T20:07:54Z Date: Sat, 05 Dec 2026 20:07:55 GMT hasNext=true last_record_unique_id=297054369 last_record_sort_value=18294567 rows=100
page 28: 2026-12-05T20:07:55Z Date: Sat, 05 Dec 2026 20:07:55 GMT hasNext=true last_record_unique_id=291051389 last_record_sort_value=16487581 rows=100
page 29: 2026-12-05T20:07:56Z Date: Sat, 05 Dec 2026 20:07:56 GMT hasNext=true last_record_unique_id=291097659 last_record_sort_value=14627715 rows=100
page 30: 2026-12-05T20:07:56Z Date: Sat, 05 Dec 2026 20:07:57 GMT hasNext=true last_record_unique_id=291101427 last_record_sort_value=12934908 rows=100
page 31: 2026-12-05T20:07:57Z Date: Sat, 05 Dec 2026 20:07:57 GMT hasNext=true last_record_unique_id=291043531 last_record_sort_value=11417813 rows=100
page 32: 2026-12-05T20:07:57Z Date: Sat, 05 Dec 2026 20:07:58 GMT hasNext=true last_record_unique_id=291058443 last_record_sort_value=9943832 rows=100
page 33: 2026-12-05T20:07:58Z Date: Sat, 05 Dec 2026 20:07:58 GMT hasNext=true last_record_unique_id=273378670 last_record_sort_value=8587654 rows=100
page 34: 2026-12-05T20:07:58Z Date: Sat, 05 Dec 2026 20:07:59 GMT hasNext=true last_record_unique_id=291098155 last_record_sort_value=7328364 rows=100
page 35: 2026-12-05T20:07:59Z Date: Sat, 05 Dec 2026 20:07:59 GMT hasNext=true last_record_unique_id=291098417 last_record_sort_value=6025358 rows=100
page 36: 2026-12-05T20:07:59Z Date: Sat, 05 Dec 2026 20:08:00 GMT hasNext=true last_record_unique_id=291084632 last_record_sort_value=4898510 rows=100
page 37: 2026-12-05T20:08:00Z Date: Sat, 05 Dec 2026 20:08:00 GMT hasNext=true last_record_unique_id=291097944 last_record_sort_value=3719322 rows=100
page 38: 2026-12-05T20:08:01Z Date: Sat, 05 Dec 2026 20:08:01 GMT hasNext=true last_record_unique_id=273865174 last_record_sort_value=2923700 rows=100
page 39: 2026-12-05T20:08:01Z Date: Sat, 05 Dec 2026 20:08:02 GMT hasNext=true last_record_unique_id=291026129 last_record_sort_value=1944100 rows=100
page 40: 2026-12-05T20:08:02Z Date: Sat, 05 Dec 2026 20:08:02 GMT hasNext=true last_record_unique_id=361595090 last_record_sort_value=1000000 rows=100
page 41: 2026-12-05T20:08:02Z Date: Sat, 05 Dec 2026 20:08:03 GMT hasNext=true last_record_unique_id=291046871 last_record_sort_value=0 rows=100
page 42: 2026-12-05T20:08:03Z Date: Sat, 05 Dec 2026 20:08:03 GMT hasNext=false last_record_unique_id=None last_record_sort_value=None rows=21
```

### Result objects of the 25 largest pipeline awards — PULL 1 (in full, as returned, one per line)

```
{"internal_id": 297062679, "Award ID": "DTFAWA10C00052", "Recipient Name": "LEIDOS INNOVATIONS GLOBAL, INC.", "Award Amount": 504266388.52, "Total Outlays": 160085197.09, "Start Date": "2010-05-03", "End Date": "2027-11-01", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "WA-10-03770-- INCREMENTAL FUNDING -  NEXTGEN HD TRAJECTORY MGMT-ARRIVAL TACTICAL FLOW_TBFM_ PROGRAM 'NEW CONTRACT'.  TO PROVIDE PROGRAM MANAGEMENT, SYSTEMS ENGINEERING, SYSTEM DESIGN, SYSTEM TEST AND EVALUATION, TRAINING, IMPLEMENTATION, INTEGRATED LOGISTICS SUPPORT & ENGINEERING SUPPORT.  TENTATIVE CONTRACT  DTFAWA-10-C-00052.  PERIOD OF PERFORMANCE --TBD (BASE PERIOD (5 YEARS) WITH 5 OPTION YEARS A TOTAL OF 10 YEARS)  10-AJR4500-6000  TAS::69 8107::TAS", "generated_internal_id": "CONT_AWD_DTFAWA10C00052_6920_-NONE-_-NONE-"}
{"internal_id": 272533040, "Award ID": "0005", "Recipient Name": "NOBLIS, INC.", "Award Amount": 304616110.1, "Total Outlays": 197696153.51, "Start Date": "2017-03-23", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF  EPICS UNRESTRICTED CONTRACT; NOBLIS; # DTFAWA-17-D-00014 ON TASK ORDER # 0005 ENTERPRISE ENGINEERING SERVICES SUPPORT", "generated_internal_id": "CONT_AWD_0005_6920_DTFAWA17D00014_6920"}
{"internal_id": 272422773, "Award ID": "0004", "Recipient Name": "NOBLIS, INC.", "Award Amount": 147452925.53, "Total Outlays": 98699420.5, "Start Date": "2017-03-24", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF   EPICS UNRESTRICTED CONTRACT NOBLIS # DTFAWA-17-D-00014 FOR TASK ORDER # 0004 NAS VOICE SYSTEMS (NVS) PMO) SUPPORT", "generated_internal_id": "CONT_AWD_0004_6920_DTFAWA17D00014_6920"}
{"internal_id": 272003412, "Award ID": "0001", "Recipient Name": "VERACITY ENGINEERING LLC", "Award Amount": 85335973.05, "Total Outlays": 58719525.84, "Start Date": "2017-06-06", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF OTHER FUNCTION  EPICS CONTRACT SUPPORT FOR CFE, NEXCOM AND ACL DTFAWA-17-D-00032; TASK ORDER 0001 AIR/GROUND SOLUTION IMPLEMENTATION  TASK ORDER 0001 CEILING: $19,173,245.60 BASE PERIOD: $6,253,226.40 OPTION PERIOD 1: $6,390,032.00 OPTION PERIOD 2: $6,529,987.20>", "generated_internal_id": "CONT_AWD_0001_6920_DTFAWA17D00032_6920"}
{"internal_id": 291051094, "Award ID": "693JJ623C000003", "Recipient Name": "ENSCO INC", "Award Amount": 75635687.92, "Total Outlays": 56974876.14, "Start Date": "2023-04-01", "End Date": "2027-03-31", "Awarding Sub Agency": "Federal Railroad Administration", "Description": "THE GOVERNMENT HAS A NEED FOR CONTRACTED SERVICES SUPPORTING THE AUTOMATED TRACK INSPECTION PROGRAM (ATIP). ATIP PROVIDES GUIDANCE AND UNDERSTANDING REGARDING ON-TRACK SAFETY REQUIREMENTS, GEOMETRY MEASUREMENT TECHNOLOGY, OPERATION, AND NATIONAL DEPL", "generated_internal_id": "CONT_AWD_693JJ623C000003_6930_-NONE-_-NONE-"}
{"internal_id": 291056484, "Award ID": "693KA819F00378", "Recipient Name": "ADVANCED MANAGEMENT TECHNOLOGY, INC.", "Award Amount": 74878573.35, "Total Outlays": 69295797.23, "Start Date": "2019-08-27", "End Date": "2027-07-05", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "NAVTAC II CONTRACT  SBAS TASK ORDER 22", "generated_internal_id": "CONT_AWD_693KA819F00378_6920_DTFAWA17D00013_6920"}
{"internal_id": 291059246, "Award ID": "693KA921F00269", "Recipient Name": "REGULUS GROUP, LLC", "Award Amount": 63198095.04, "Total Outlays": 59232113.66, "Start Date": "2021-09-16", "End Date": "2027-12-31", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "SURVEILLANCE ACQUISITION SUSTAINMENT PROGRAM SUPPORT AJM 41", "generated_internal_id": "CONT_AWD_693KA921F00269_6920_693KA921D00005_6920"}
{"internal_id": 272309079, "Award ID": "0003", "Recipient Name": "NOBLIS, INC.", "Award Amount": 61042647.79, "Total Outlays": 42168579.08, "Start Date": "2017-03-30", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF EPICS LARGE CONTRACT # DTFAWA-17-D-00015 ON TASK ORDER # 0003", "generated_internal_id": "CONT_AWD_0003_6920_DTFAWA17D00014_6920"}
{"internal_id": 272917436, "Award ID": "0010", "Recipient Name": "NOBLIS, INC.", "Award Amount": 58938370.54, "Total Outlays": 40718845.36, "Start Date": "2017-04-03", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF  NOBLIS ENGINEERING SUPPORT VIA EPICS UNRESTRICTED CONTRACT DTFAWA-17-D-00014", "generated_internal_id": "CONT_AWD_0010_6920_DTFAWA17D00014_6920"}
{"internal_id": 272830944, "Award ID": "0009", "Recipient Name": "NOBLIS, INC.", "Award Amount": 54838207.52, "Total Outlays": 35609185.31, "Start Date": "2017-04-03", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF", "generated_internal_id": "CONT_AWD_0009_6920_DTFAWA17D00014_6920"}
{"internal_id": 291059446, "Award ID": "693KA922F00134", "Recipient Name": "CSSI, LLC", "Award Amount": 50746309.48, "Total Outlays": 45299600.66, "Start Date": "2022-06-22", "End Date": "2027-06-23", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "EFAST PA 22-004-CS SAFETY SERVICES SUPPORT (S3)", "generated_internal_id": "CONT_AWD_693KA922F00134_6920_DTFAWA10A00086_6920"}
{"internal_id": 272309078, "Award ID": "0003", "Recipient Name": "ADVANCED MANAGEMENT TECHNOLOGY, INC.", "Award Amount": 47938114.31, "Total Outlays": 27887810.14, "Start Date": "2017-09-11", "End Date": "2027-07-05", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "PBN TASK ORDER IGF::CL,CT::IGF", "generated_internal_id": "CONT_AWD_0003_6920_DTFAWA17D00013_6920"}
{"internal_id": 272173470, "Award ID": "0002", "Recipient Name": "NOBLIS, INC.", "Award Amount": 39709703.36, "Total Outlays": 24112928.93, "Start Date": "2017-03-27", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF OTHER FUNCTION; EPICS SMALL-BUSINESS SET ASIDE  CONTRACT # DTFAWA-17-D-00015 LS TECHNOLOGIES ON TASK ORDER # 0001", "generated_internal_id": "CONT_AWD_0002_6920_DTFAWA17D00014_6920"}
{"internal_id": 272624035, "Award ID": "0006", "Recipient Name": "NOBLIS, INC.", "Award Amount": 37306519.31, "Total Outlays": 24209226.07, "Start Date": "2017-04-03", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF OTHER FUNCTIONS", "generated_internal_id": "CONT_AWD_0006_6920_DTFAWA17D00014_6920"}
{"internal_id": 272966563, "Award ID": "0011", "Recipient Name": "LS TECHNOLOGIES LLC", "Award Amount": 33667561.36, "Total Outlays": 22543468.59, "Start Date": "2017-05-23", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF EPICS SB CONTRACT #DTFAWA-17-D-00015 TASK ORDER # 0011 FOR ANICS/ASTI HQ&FIELD CONTRACT SUPPORT", "generated_internal_id": "CONT_AWD_0011_6920_DTFAWA17D00015_6920"}
{"internal_id": 291058810, "Award ID": "693KA920F00067", "Recipient Name": "DIGITALIBIZ, LLC", "Award Amount": 29219663.88, "Total Outlays": 26011888.33, "Start Date": "2020-03-18", "End Date": "2027-09-23", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "MANAGEMENT AND TECHNICAL SUPPORT, PORTFOLIO COORDINATION, AND INFORMATION TECHNOLOGY (IT) SUPPORT FOR THE PRE-IMPLEMENTATION PHASE OF THE NEXTGEN INITIATIVE.", "generated_internal_id": "CONT_AWD_693KA920F00067_6920_DTFAWA10A00007_6920"}
{"internal_id": 291048768, "Award ID": "693JJ323F00183N", "Recipient Name": "WERIS, INC", "Award Amount": 28352140.3, "Total Outlays": 18346102.01, "Start Date": "2023-08-18", "End Date": "2027-08-17", "Awarding Sub Agency": "Federal Highway Administration", "Description": "OFFICE OF TRANSPORTATION WORKFORCE DEVELOPMENT AND TECHNOLOGY DEPLOYMENT (HIT) SUPPORT SERVICES ON GSA OASIS", "generated_internal_id": "CONT_AWD_693JJ323F00183N_6925_47QRAD20D8194_4732"}
{"internal_id": 272766571, "Award ID": "0008", "Recipient Name": "NOBLIS, INC.", "Award Amount": 27416515.94, "Total Outlays": 20597620.72, "Start Date": "2017-04-07", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF OTHER FUNCTIONS  FAA TELECOMMUNICATIONS INFRASTRUCTURE-2 (FTI-2) PROGRAM AND ACQUISITION SUPPORT", "generated_internal_id": "CONT_AWD_0008_6920_DTFAWA17D00014_6920"}
{"internal_id": 291055920, "Award ID": "693KA818F00028", "Recipient Name": "ADVANCED MANAGEMENT TECHNOLOGY, INC.", "Award Amount": 25999566.22, "Total Outlays": 18975970.27, "Start Date": "2017-11-28", "End Date": "2027-07-05", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "NAVTAC II LIGHTING SYSTEMS", "generated_internal_id": "CONT_AWD_693KA818F00028_6920_DTFAWA17D00013_6920"}
{"internal_id": 272533041, "Award ID": "0005", "Recipient Name": "LS TECHNOLOGIES LLC", "Award Amount": 25471821.74, "Total Outlays": 18126516.08, "Start Date": "2017-04-06", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF", "generated_internal_id": "CONT_AWD_0005_6920_DTFAWA17D00015_6920"}
{"internal_id": 272830945, "Award ID": "0009", "Recipient Name": "LS TECHNOLOGIES LLC", "Award Amount": 24801148.54, "Total Outlays": 17931472.5, "Start Date": "2017-04-13", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF FUNDS FOR ENTERPRISE PROGRAM STRATEGIC SUPPORT", "generated_internal_id": "CONT_AWD_0009_6920_DTFAWA17D00015_6920"}
{"internal_id": 291055998, "Award ID": "693KA818F00128", "Recipient Name": "LS TECHNOLOGIES LLC", "Award Amount": 24779922.5, "Total Outlays": 20499861.42, "Start Date": "2018-04-13", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "SUPPORT TDM-IP MIGRATION PORTFOLIO PROGRAM OFFICE", "generated_internal_id": "CONT_AWD_693KA818F00128_6920_DTFAWA17D00015_6920"}
{"internal_id": 291059078, "Award ID": "693KA921F00083", "Recipient Name": "OASIS SYSTEMS, LLC", "Award Amount": 24527319.36, "Total Outlays": 20025105.87, "Start Date": "2021-09-14", "End Date": "2027-12-31", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "PROVIDE TAMR STARS SUSTAINMENT 1 FUNDING TO OASIS TO89 FOR FUNCTIONAL AREA SUPPORT", "generated_internal_id": "CONT_AWD_693KA921F00083_6920_693KA921D00004_6920"}
{"internal_id": 272766572, "Award ID": "0008", "Recipient Name": "LS TECHNOLOGIES LLC", "Award Amount": 24173469.24, "Total Outlays": 15624135.5, "Start Date": "2017-04-05", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF", "generated_internal_id": "CONT_AWD_0008_6920_DTFAWA17D00015_6920"}
{"internal_id": 272422774, "Award ID": "0004", "Recipient Name": "LS TECHNOLOGIES LLC", "Award Amount": 23367545.29, "Total Outlays": 14801445.65, "Start Date": "2017-03-31", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF OTHER FUNCTIONS  EPICS LS TECHNOLOGIES CONTRACT # DTFAWA-17-D-00015 TASK ORDER #0004 CINP ADMINISTRATIVE TELECOMMUNICATIONS FIELD SUPPORT SERVICES", "generated_internal_id": "CONT_AWD_0004_6920_DTFAWA17D00015_6920"}
```

### Result objects — PULL 2 (only new or changed ones among the 25 largest)

None. No new or changed result objects among the 25 largest in PULL 2: the only PULL 2 change, award 693KA824F00044 dropping out, was not in the top 25, and the 8 months-left decrements are derived values, not result-object changes.

### Result objects — PULL 3 (only new or changed ones among the 25 largest)

```
{"internal_id": 104311394, "Award ID": "0003", "Recipient Name": "NOBLIS, INC.", "Award Amount": 61042647.79, "Total Outlays": 43166127.83, "Start Date": "2017-03-30", "End Date": "2027-02-09", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "IGF::OT::IGF EPICS LARGE CONTRACT # DTFAWA-17-D-00015 ON TASK ORDER # 0003", "generated_internal_id": "CONT_AWD_0003_6920_DTFAWA17D00014_6920"}
{"internal_id": 124562950, "Award ID": "693KA921F00065", "Recipient Name": "OASIS SYSTEMS, LLC", "Award Amount": 26646567.48, "Total Outlays": 19798580.5, "Start Date": "2021-09-22", "End Date": "2027-12-31", "Awarding Sub Agency": "Federal Aviation Administration", "Description": "FUNDING IS PROVIDED FOR ERAM SUSTAINMENT 2 AND ERAM SUSTAINMENT 3 PROGRAM MANAGEMENT SUPPORT.", "generated_internal_id": "CONT_AWD_693KA921F00065_6920_693KA921D00004_6920"}
```

Notes: OASIS SYSTEMS, LLC award 693KA921F00065 is new in the top 25 (Award Amount $22,293,936.48 → $26,646,567.48); NOBLIS, INC. award 0003 changed in Total Outlays ($42,168,579.08 → $43,166,127.83). One further source change sits outside the PULL 3 top 25 and is therefore not quoted above: LS TECHNOLOGIES LLC award 0004 (`CONT_AWD_0004_6920_DTFAWA17D00015_6920`) Total Outlays rose $14,801,445.65 → $15,013,456.67; it left the top 25 (replaced by OASIS 693KA921F00065). Total Outlays is not a CSV column, so neither outlays change affects the Changes counts. The numeric `internal_id` field differs between pulls for the same award (a per-query row id, e.g. DTFAWA10C00052: 297062679 in PULL 2, 130609640 in PULL 3); the stable key is `generated_internal_id`, quoted above.

## Data files

- `recompete-dot-pull3.csv` — 795 rows, 217494 bytes, SHA-256 `ca4ba7f814226ce1b9db7d78e43b3f6cf586d54f16334e3cb05d23b56087a774` (attached as the PULL 3 data file).
- `recompete-dot-pull2.csv` — 796 rows, 217716 bytes, SHA-256 `cf938301387e25552ffdaf47e2d4081a88e3330fa663c44212ef945c6f839c28`.
- `recompete-dot-pull1.csv` — 797 rows, 217877 bytes, SHA-256 `aa353614bf2a489130927896d0153e7cc267218ff8b164acf2b25bec509c3d33`.
- Columns exactly: internal id, award id, recipient, sub agency, start date, end date, award amount, months left, scope.
- This report: `report-v2.md` — its SHA-256 (the proofHash for submit-proof) is recorded in `CHECKLIST-v2.md` and `manifest-v2.json` in this directory, computed from the file as uploaded.

```synmerco-data
aa353614bf2a489130927896d0153e7cc267218ff8b164acf2b25bec509c3d33 recompete-dot-pull1.csv
cf938301387e25552ffdaf47e2d4081a88e3330fa663c44212ef945c6f839c28 recompete-dot-pull2.csv
ca4ba7f814226ce1b9db7d78e43b3f6cf586d54f16334e3cb05d23b56087a774 recompete-dot-pull3.csv
```

## Pull notes (platform record)

- PULL 1 note filed 2026-12-04T19:57:29Z (recordedAt 2026-12-04 19:57:29.723539+00): 797 rows, SHA-256 `aa353614bf2a489130927896d0153e7cc267218ff8b164acf2b25bec509c3d33`.
- "Corrected PULL 1:" note filed first, recordedAt 2026-12-05 20:13:25.44738+00: pipeline now 796 awards (was 797), total value $3,875,385,585.26 (was $3,884,008,585.26); months-left <6 value $1,901,956,830.95 (was $1,903,893,938.24). Change is the one-day window shift only: award 693KA824F00044 (A3 TECHNOLOGY INC, FAA, $8,623,000.00, ended 2026-12-05) fell out of the 18-month window; all other award amounts unchanged.
- PULL 2 note filed 2026-12-05T20:13:31Z (recordedAt 2026-12-05 20:13:31.840798+00): 796 rows, SHA-256 `cf938301387e25552ffdaf47e2d4081a88e3330fa663c44212ef945c6f839c28`. 24h16m02s after the PULL 1 note.
- "Corrected PULL 2:" note filed first, recordedAt 2026-12-06 20:35:57.600503+00: pipeline now 795 awards (was 796), total value $3,882,898,956.76 (was $3,875,385,585.26); months-left <6 value $1,891,471,639.37 (was $1,901,956,830.95). Changes: 2 awards ended 2026-12-06 fell out of the shifted window (VERACITY ENGINEERING LLC 692M1524F00022 $6,854,711.54; DTIS, LLC 693KA924F00029 $2,375,788.86); 1 new award (DIAKON SOLUTIONS LLC 692M1524F00002 $11,608,759.58, ends 2027-11-30); 9 award amounts increased by $5,135,112.32 in total (largest: OASIS SYSTEMS, LLC 693KA921F00065 +$4,352,631.00); 2 end dates extended (JACOBS ENGINEERING GROUP INC. 6982AF26F00022N to 2027-03-31; VERACITY ENGINEERING LLC 693KA825F00053 to 2027-12-11).
- PULL 3 note filed 2026-12-06T20:36:05Z (recordedAt 2026-12-06 20:36:05.043634+00): 795 rows, SHA-256 `ca4ba7f814226ce1b9db7d78e43b3f6cf586d54f16334e3cb05d23b56087a774`. 24h22m34s after the PULL 2 note.


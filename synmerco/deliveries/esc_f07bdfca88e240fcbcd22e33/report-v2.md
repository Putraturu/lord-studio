# Rival contract totals — Amentum, V2X, Serco, KBR, Booz Allen Hamilton (USAspending, 2025-10-01 to 2026-12-06)

## Summary

Across the five rivals, 6,074 awards totalling $144,125,870,146.05 in Award Amount and $20,570,669,991.81 in Total Outlays (2,937 rows report no Total Outlays) were held on 2026-12-06. Amentum is the largest book at $41,171,810,213.03 across 2,911 awards, followed by Booz Allen Hamilton at $37,704,318,024.42 across 1,072 awards. The Department of Defense dominates every rival's book. 1,209 awards worth $50,296,445,926.72 end within 12 months after the pull date (End Date 2026-12-06 through 2027-12-06 inclusive, recounted from the corrected PULL 3 CSV: Amentum 277, Booz Allen Hamilton 408). Against PULL 2, 22 awards are new, 1 is gone, and 72 changed (67 Total Outlays, 5 Award Amount, 2 End Date — 2 rows changed in more than one column).

## Job

- Escrow: `esc_f07bdfca88e240fcbcd22e33`
- Seller: Lord Quant — `did:pkh:eip155:8453:0x498802E6D259FD6769d29606E4F55Ddc27461052`
- Buyer: `did:pkh:eip155:8453:0x9563e11bDB95F111Fe2a3334643B671e616ff009`
- Bid: $2.80 (source bid 138493); platform fee $0.09; net to seller $2.71
- Awarded: 2026-12-04T16:28:28Z. Earliest submit: 2026-12-06T16:28:28Z. Deliver by: 2026-12-09T00:28:28Z.
- Revision: resubmission after evaluator revision 1 of 3 (2026-12-07): corrected dedupe (all kept rows present), PROOF completed for PULL 1 and PULL 2, 12-month window recounted inclusive of the pull date.
- Source: USAspending `POST /api/v2/search/spending_by_award/`, no key. One search per rival (Amentum; V2X; Serco; KBR; Booz Allen Hamilton), contract award types A–D, recipient search text exact, action dates 2025-10-01 through the pull date, fields: Award ID, Recipient Name, Award Amount, Total Outlays, Start Date, End Date, Awarding Agency, Awarding Sub Agency, Description. Limit 100 per page, sorted by Award ID ascending, pages followed until hasNext is false.
- Deliverables: this report (D1), `rivals-c-pull1-v2.csv` (D2), `rivals-c-pull2-v2.csv` (D3) and `rivals-c-pull3-v2.csv` (D4). The v1 files (`rivals-c-pull1.csv`, `rivals-c-pull2.csv`, `rivals-c-pull3.csv`) are superseded by the corrected -v2 files and are not attached to this revision.

## Method

Each pull ran on a GitHub Actions runner (POSTs to api.usaspending.gov stall from the seller's VM; GETs work — the pull script is `pull1.py` in this directory, run as `pull1`/`pull2`/`pull3` with only the pull date changed). One POST per rival per page, limit 100, sorted by Award ID ascending, following hasNext until false. A result is kept for a rival when the rival name (case-insensitive) appears in its Recipient Name; results that do not match are kept apart and counted, not silently dropped. A kept row belongs to one rival only, the first in rival order (Amentum, V2X, Serco, KBR, Booz Allen Hamilton). One row is kept per kept award: only an exact repeated row — the same award returned under two rival searches — is removed, keeping the first rival's copy. Two distinct awards that share an Award ID under one agency are both kept, as separate rows. All figures are 2 decimals, half away from zero, from unrounded values. Total Outlays is summed over rows that report one; rows with no Total Outlays are counted separately and excluded from that sum.

## Totals per rival (PULL 3)

| Rival | Awards | Award Amount ($) | Total Outlays ($) | Rows with no Total Outlays |
|---|---:|---:|---:|---:|
| Amentum | 2,911 | 41,171,810,213.03 | 6,914,634,105.83 | 1,491 |
| V2X | 928 | 23,678,197,875.03 | 1,477,172,881.02 | 619 |
| Serco | 518 | 8,951,969,813.80 | 1,518,904,815.94 | 341 |
| KBR | 645 | 32,619,574,219.77 | 3,620,163,289.00 | 274 |
| Booz Allen Hamilton | 1,072 | 37,704,318,024.42 | 7,039,794,900.02 | 212 |
| **Total** | **6,074** | **144,125,870,146.05** | **20,570,669,991.81** | **2,937** |

## Top 3 awarding agencies per rival (ties: name)

### Amentum

| Awarding Agency | Awards | Award Amount ($) |
|---|---:|---:|
| Department of Defense | 675 | 31,760,751,740.08 |
| National Aeronautics and Space Administration | 66 | 4,774,169,989.89 |
| Department of Homeland Security | 27 | 2,811,901,927.66 |

### V2X

| Awarding Agency | Awards | Award Amount ($) |
|---|---:|---:|
| Department of Defense | 899 | 22,020,536,213.39 |
| General Services Administration | 1 | 674,230,018.00 |
| Department of Justice | 8 | 468,195,613.63 |

### Serco

| Awarding Agency | Awards | Award Amount ($) |
|---|---:|---:|
| Department of Defense | 443 | 6,330,836,432.62 |
| Department of Health and Human Services | 3 | 1,845,096,651.26 |
| Department of Homeland Security | 17 | 394,921,696.60 |

### KBR

| Awarding Agency | Awards | Award Amount ($) |
|---|---:|---:|
| Department of Defense | 454 | 27,990,249,575.80 |
| National Aeronautics and Space Administration | 25 | 3,595,441,533.76 |
| General Services Administration | 16 | 500,127,375.07 |

### Booz Allen Hamilton

| Awarding Agency | Awards | Award Amount ($) |
|---|---:|---:|
| General Services Administration | 88 | 13,635,459,906.36 |
| Department of Defense | 457 | 13,324,684,656.27 |
| Department of Veterans Affairs | 34 | 5,533,425,094.81 |

## Five biggest awards per rival (ties: Award ID)

One-line scope taken from the award's Description as returned. Total Outlays shown as returned; blank means the source returned none.

### Amentum

| Award ID | Award Amount ($) | Total Outlays ($) | End Date | Awarding Agency | Scope |
|---|---:|---:|---|---|---|
| 0004 | 7,376,022,275.01 |  | 2022-06-30 | Department of Defense | LOGCAP IV SERVICES IN AFGHANISTAN |
| 80MSFC18C0011 | 2,025,688,406.71 | 1,608,719,947.49 | 2027-05-31 | National Aeronautics and Space Administration | ENGINEERING SERVICES AND SCIENCE CAPABILITY AUGMENTATION (ESSCA) |
| 70CDCR26C00000016 | 1,567,740,203.04 | 255,960,685.95 | 2027-11-30 | Department of Homeland Security | THE PURPOSE OF THIS CONTRACT IS TO PROVIDE DETENTION, TRANSPORTATION AND MEDICAL SERVICES AT THE CAMP EAST MONTANA … |
| 0003 | 1,258,608,406.08 |  | 2025-11-21 | Department of Defense | IGF::OT::IGF ENHANCED ARMY GLOBAL LOGISTICS ENTERPRISE (EAGLE) - ARMY PREPOSITIONED STOCK (APS)-5 KUWAIT/QATAR, … |
| 0002 | 1,196,275,495.68 |  | 2025-12-22 | Department of Defense | IGF::OT::IGF |

### V2X

| Award ID | Award Amount ($) | Total Outlays ($) | End Date | Awarding Agency | Scope |
|---|---:|---:|---|---|---|
| W52P1J10C0062 | 4,815,704,492.89 | 27,108,689.35 | 2023-08-28 | Department of Defense | KUWAIT BASE OPERATIONS AND SECURITY SUPPORT SERVICES |
| W52P1J19F0400 | 2,265,448,772.76 | 30,172,299.36 | 2026-12-31 | Department of Defense | LOGISTICS CIVIL AUGMENTATION PROGRAM (LOGCAP) V SUPPORT SERVICES IN KUWAIT |
| N6852022F7005 | 1,747,074,800.95 | 360,480,694.96 | 2026-12-31 | Department of Defense | T45 CLS CMMARS TASK ORDER, MATERIALS - AIRCRAFT MAINTENANCE |
| W52P1J19F0402 | 1,532,996,426.45 | 0.00 | 2026-12-21 | Department of Defense | LOGISTICS CIVIL AUGMENTATION PROGRAM (LOGCAP) V AWARD FOR IRAQ. |
| W52P1J19F0398 | 951,241,789.49 | 0.00 | 2027-06-12 | Department of Defense | LOGISTICS CIVIL AUGUMENTATION PROGRAM (LOGCAP) V AWARD FOR PACOM-KWAJALEIN. |

### Serco

| Award ID | Award Amount ($) | Total Outlays ($) | End Date | Awarding Agency | Scope |
|---|---:|---:|---|---|---|
| 75FCMC18F0045 | 1,032,865,950.58 | 428,992,615.50 | 2023-06-30 | Department of Health and Human Services | ELIGIBILITY SUPPORT |
| 75FCMC23F0010 | 786,064,459.89 | 585,504,309.16 | 2027-06-30 | Department of Health and Human Services | ELIGIBILITY SUPPORT |
| W911S018C0004 | 508,382,879.40 | 120,780,759.02 | 2026-09-14 | Department of Defense | MISSION COMMAND TRAINING PROGRAM (MCTP) |
| N6660422F3004 | 383,298,209.46 |  | 2027-01-31 | Department of Defense | PROGRAM MANAGEMENT, FINANCIAL AND BUSINESS MANAGEMENT, TECHNICAL AND ENGINEERING MANAGEMENT, INTEGRATED LOGISTICS … |
| HSSCCG09C00007 | 321,279,225.77 | 0.00 | 2016-01-29 | Department of Homeland Security | NATIONAL BENEFITS CENTER (NBC) RECORDS SUPPORT PROGRAM |

### KBR

| Award ID | Award Amount ($) | Total Outlays ($) | End Date | Awarding Agency | Scope |
|---|---:|---:|---|---|---|
| 0159 | 8,949,368,388.58 |  | 2012-09-30 | Department of Defense | FOLLOW ON TASK ORDER TO 139 IS NOW TASK ORDER 159 |
| W52P1J19F0394 | 2,351,123,027.05 | 180,868.19 | 2027-03-29 | Department of Defense | LOGISTIC CIVIL AUGMENTATION PROGRAM (LOGCAP) V AWARD FOR EUCOM PERFORMANCE TASK ORDER. |
| W52P1J21F0454 | 1,654,082,845.44 | 390,665,425.17 | 2022-03-12 | Department of Defense | TASK ORDER AWARD FOR LOGCAP SUPPORT TO OPERATION ALLIES REFUGE FOR SUPPORT AT FT. BLISS, TX FT. MCCOY, WI FT. PICKETT, … |
| 80JSC017C0006 | 1,057,078,261.39 | 899,951,348.64 | 2026-07-31 | National Aeronautics and Space Administration | IGF::CT::IGFMSOC FPDS-NG MISSION SYSTEMS OPERATIONS CONTRACT (MSOC) |
| 0116 | 954,043,690.24 |  | 2012-09-30 | Department of Defense | (no description returned) |

### Booz Allen Hamilton

| Award ID | Award Amount ($) | Total Outlays ($) | End Date | Awarding Agency | Scope |
|---|---:|---:|---|---|---|
| 36C10B21N10070021 | 1,364,336,312.22 | 1,110,531,810.34 | 2026-08-07 | Department of Veterans Affairs | TRANSFORMATION TWENTY-ONE TOTAL TECHNOLOGY NEXT GENERATION (T4NG) TASK ORDER - BENEFITS INTEGRATED DELIVERY |
| 47QFCA22F0047 | 1,305,451,407.53 | -5,684.70 | 2027-09-05 | General Services Administration | TASK ORDER AWARD |
| 36C10B21N10150056 | 1,138,891,386.64 | 545,978,010.74 | 2025-04-15 | Department of Veterans Affairs | PRODUCT AND TECHNOLOGY ECOSYSTEM MANAGEMENT SERVICES (PTEMS)WHICH INCLUDES PRODUCT DELIVERY AND LIFECYCLE MANAGEMENT TO … |
| 47QFCA20F0014 | 1,066,387,866.16 | -685,930.35 | 2025-06-25 | General Services Administration | THE PURPOSE OF THIS EFFORT IS TO ACQUIRE CONTRACTOR SERVICES TO PROVIDE REAL-TIME, COMPREHENSIVE THREAT ANALYSIS AND … |
| 47QFCA24F0037 | 898,309,153.00 | 0.00 | 2027-09-09 | General Services Administration | SERVICE SOLUTIONS FOR MODERNIZATION ANALYSIS READINESS CAPABILITY THREAT AND TRAINING SSMARTT |

## Sub agencies with 2 or more awards, per rival

### Amentum (26 sub agencies)

- Federal Acquisition Service: 2008 awards, $671,176,675.43
- Department of the Navy: 315 awards, $5,325,868,209.98
- Department of the Air Force: 202 awards, $5,776,470,668.13
- Department of the Army: 67 awards, $17,967,617,637.94
- National Aeronautics and Space Administration: 66 awards, $4,774,169,989.89
- Environmental Protection Agency: 45 awards, $22,189,277.97
- Defense Logistics Agency: 43 awards, $299,547,354.17
- Department of State: 38 awards, $584,508,512.82
- Missile Defense Agency: 24 awards, $2,029,541,314.89
- Federal Aviation Administration: 19 awards, $40,869,614.40
- U.S. Coast Guard: 14 awards, $12,148,943.36
- Defense Contract Management Agency: 8 awards, $242,170,960.95
- Public Buildings Service: 7 awards, $32,806,376.19
- Centers for Disease Control and Prevention: 6 awards, $7,889,627.97
- Departmental Offices: 5 awards, $128,637,189.46
- Defense Information Systems Agency: 5 awards, $34,209,854.09
- Federal Emergency Management Agency: 5 awards, $21,968,024.25
- Defense Threat Reduction Agency: 4 awards, $48,628,304.85
- U.S. Special Operations Command: 4 awards, $17,410,358.75
- Federal Bureau of Investigation: 3 awards, $111,788,854.19
- Office of Procurement Operations: 3 awards, $34,460,181.12
- Defense Advanced Research Projects Agency: 3 awards, $19,287,076.33
- Internal Revenue Service: 2 awards, $81,915,510.63
- Office of the Assistant Secretary for Financial Resources: 2 awards, $13,668,621.26
- Transportation Security Administration: 2 awards, $586,666.74
- Offices, Boards and Divisions: 2 awards, $375,346.66

### V2X (14 sub agencies)

- Defense Logistics Agency: 557 awards, $4,965,872.97
- Department of the Navy: 141 awards, $2,875,650,029.18
- Defense Contract Management Agency: 106 awards, $4,437,002,438.49
- Department of the Air Force: 65 awards, $2,404,441,964.97
- Department of the Army: 23 awards, $12,246,230,844.87
- Transportation Security Administration: 9 awards, $277,940,083.95
- Federal Bureau of Investigation: 5 awards, $13,002,610.05
- Defense Threat Reduction Agency: 4 awards, $43,944,228.91
- National Aeronautics and Space Administration: 3 awards, $84,302,915.66
- Drug Enforcement Administration: 2 awards, $288,552,149.22
- Department of State: 2 awards, $134,090,766.98
- Federal Aviation Administration: 2 awards, $11,320,788.84
- Food and Drug Administration: 2 awards, $7,204,014.58
- U.S. Coast Guard: 2 awards, $377,460.00

### Serco (15 sub agencies)

- Department of the Navy: 313 awards, $3,569,770,202.91
- Defense Contract Management Agency: 57 awards, $1,288,597,162.93
- Department of the Air Force: 47 awards, $541,620,825.68
- Environmental Protection Agency: 23 awards, $17,201,251.78
- Department of the Army: 14 awards, $916,893,907.40
- Federal Emergency Management Agency: 11 awards, $60,991,160.38
- Federal Acquisition Service: 8 awards, $72,127,511.84
- U.S. Patent and Trademark Office: 8 awards, $19,080,665.54
- U.S. Special Operations Command: 8 awards, $3,625,551.15
- GAO, Except Comptroller General: 6 awards, $7,533,488.43
- Centers for Medicare and Medicaid Services: 3 awards, $1,845,096,651.26
- Federal Aviation Administration: 3 awards, $53,226,346.78
- U.S. Coast Guard: 3 awards, $5,649,832.50
- Office of the Assistant Secretary for Administration and Management: 2 awards, $73,456,752.20
- Missile Defense Agency: 2 awards, $500.00

### KBR (18 sub agencies)

- Department of the Navy: 187 awards, $1,987,829,304.97
- Department of the Air Force: 150 awards, $4,896,213,728.84
- Immediate Office of the Secretary of Transportation: 76 awards, $79,713,457.50
- Department of the Army: 61 awards, $20,893,922,727.05
- U.S. Geological Survey: 48 awards, $124,877,856.02
- Defense Logistics Agency: 42 awards, $62,741,779.24
- National Aeronautics and Space Administration: 25 awards, $3,595,441,533.76
- Federal Acquisition Service: 14 awards, $499,222,894.54
- U.S. Special Operations Command: 10 awards, $137,455,867.61
- Departmental Offices: 9 awards, $37,892,945.21
- National Oceanic and Atmospheric Administration: 4 awards, $167,986,770.48
- Department of Veterans Affairs: 4 awards, $1,180,928.48
- Department of State: 2 awards, $46,677,329.84
- Missile Defense Agency: 2 awards, $10,348,818.07
- National Science Foundation: 2 awards, $5,145,760.21
- Defense Health Agency: 2 awards, $1,737,350.02
- Public Buildings Service: 2 awards, $904,480.53
- U.S. International Development Finance Corporation: 2 awards, $321,362.56

### Booz Allen Hamilton (45 sub agencies)

- Department of the Air Force: 158 awards, $5,304,827,095.71
- Department of the Navy: 138 awards, $4,311,512,244.17
- Federal Acquisition Service: 87 awards, $13,582,675,318.48
- National Aeronautics and Space Administration: 61 awards, $110,171,196.19
- Federal Aviation Administration: 60 awards, $126,890,949.85
- Food and Drug Administration: 54 awards, $213,195,765.05
- Department of the Army: 43 awards, $1,271,782,936.05
- Departmental Offices: 35 awards, $564,241,660.50
- Defense Information Systems Agency: 35 awards, $450,105,116.91
- Department of Veterans Affairs: 34 awards, $5,533,425,094.81
- Defense Contract Management Agency: 29 awards, $862,373,629.76
- National Institutes of Health: 25 awards, $549,414,598.58
- Washington Headquarters Services: 25 awards, $388,098,021.33
- Federal Emergency Management Agency: 25 awards, $192,906,256.07
- Environmental Protection Agency: 25 awards, $48,224,393.92
- Centers for Disease Control and Prevention: 19 awards, $232,006,314.06
- Department of Energy: 18 awards, $308,783,668.64
- Office of the Assistant Secretary for Administration and Management: 17 awards, $255,700,893.18
- U.S. Customs and Border Protection: 15 awards, $178,443,801.96
- Internal Revenue Service: 14 awards, $230,549,502.75
- Centers for Medicare and Medicaid Services: 13 awards, $525,509,800.12
- Federal Highway Administration: 13 awards, $20,656,169.00
- Federal Railroad Administration: 12 awards, $32,899,208.79
- Federal Bureau of Investigation: 11 awards, $260,686,324.48
- Defense Threat Reduction Agency: 10 awards, $375,848,372.81
- Office of Justice Programs: 10 awards, $51,565,185.57
- Office of Procurement Operations: 9 awards, $133,192,021.91
- Office of the Assistant Secretary for Financial Resources: 6 awards, $48,127,988.93
- Offices, Boards and Divisions: 6 awards, $19,739,289.68
- U.S. Patent and Trademark Office: 5 awards, $187,010,783.51
- National Oceanic and Atmospheric Administration: 5 awards, $31,778,431.74
- U.S. Coast Guard: 5 awards, $4,090,172.96
- National Park Service: 5 awards, $3,926,257.86
- Defense Logistics Agency: 4 awards, $576,111.55
- U.S. Cyber Command: 3 awards, $140,590,193.43
- U.S. Immigration and Customs Enforcement: 3 awards, $81,463,741.51
- Drug Enforcement Administration: 3 awards, $45,826,371.98
- USTRANSCOM: 3 awards, $27,503,173.10
- Office of the Assistant Secretary for Administration: 3 awards, $18,212,566.67
- Federal Energy Regulatory Commission: 3 awards, $4,688,332.56
- National Science Foundation: 2 awards, $409,473,118.72
- Defense Finance and Accounting Service: 2 awards, $57,281,976.24
- National Institute of Standards and Technology: 2 awards, $37,010,829.11
- Bureau of the Fiscal Service: 2 awards, $33,186,518.74
- Defense Human Resources Activity: 2 awards, $12,048,272.88

## Awards ending within 12 months after the pull date (2026-12-06 to 2027-12-06)

Window inclusive: End Date from 2026-12-06 through 2027-12-06. Recount from the corrected PULL 3 CSV (the v1 report excluded End Date 2026-12-06 itself, which missed 2 rows on the old CSV: KBR `N3319126F0164` and Booz Allen Hamilton `FA862026FB053`; the corrected counts below are from the corrected CSV, which also restores the 42 dropped rows).

| Rival | Awards ending in 12 months | Award Amount ($) |
|---|---:|---:|
| Amentum | 277 | 13,507,626,707.03 |
| V2X | 155 | 12,381,873,001.87 |
| Serco | 167 | 3,004,372,060.65 |
| KBR | 202 | 6,905,953,406.49 |
| Booz Allen Hamilton | 408 | 14,496,620,750.68 |
| **Total** | **1,209** | **50,296,445,926.72** |

## Rival × agency (8 agencies with the largest combined Award Amount; ties: name)

Columns: DoD = Department of Defense; GSA = General Services Administration; NASA = National Aeronautics and Space Administration; VA = Department of Veterans Affairs; DHS = Department of Homeland Security; HHS = Department of Health and Human Services; DOJ = Department of Justice; State = Department of State. Each cell: awards, then Award Amount ($).

| Rival | DoD | GSA | NASA | VA | DHS | HHS | DOJ | State |
|---|---|---|---|---|---|---|---|---|
| Amentum | 675, $31,760,751,740.08 | 2015, $703,983,051.62 | 66, $4,774,169,989.89 | 0, $0.00 | 27, $2,811,901,927.66 | 9, $22,761,781.84 | 5, $112,164,200.85 | 38, $584,508,512.82 |
| V2X | 899, $22,020,536,213.39 | 1, $674,230,018.00 | 3, $84,302,915.66 | 0, $0.00 | 11, $278,317,543.95 | 2, $7,204,014.58 | 8, $468,195,613.63 | 2, $134,090,766.98 |
| Serco | 443, $6,330,836,432.62 | 8, $72,127,511.84 | 0, $0.00 | 0, $0.00 | 17, $394,921,696.60 | 3, $1,845,096,651.26 | 0, $0.00 | 0, $0.00 |
| KBR | 454, $27,990,249,575.80 | 16, $500,127,375.07 | 25, $3,595,441,533.76 | 4, $1,180,928.48 | 0, $0.00 | 0, $0.00 | 1, $8,190,912.84 | 2, $46,677,329.84 |
| Booz Allen Hamilton | 457, $13,324,684,656.27 | 88, $13,635,459,906.36 | 61, $110,171,196.19 | 34, $5,533,425,094.81 | 57, $590,095,994.41 | 121, $1,611,367,033.41 | 30, $377,817,171.71 | 0, $0.00 |

| Agency (combined, all rivals) | Awards | Award Amount ($) |
|---|---:|---:|
| Department of Defense | 2,928 | 101,427,058,618.16 |
| General Services Administration | 2,128 | 15,585,927,862.89 |
| National Aeronautics and Space Administration | 155 | 8,564,085,635.50 |
| Department of Veterans Affairs | 38 | 5,534,606,023.29 |
| Department of Homeland Security | 112 | 4,075,237,162.62 |
| Department of Health and Human Services | 135 | 3,486,429,481.09 |
| Department of Justice | 44 | 966,367,899.03 |
| Department of State | 42 | 765,276,609.64 |

## Rows kept apart

203 results were held but kept apart because the rival name does not appear in the Recipient Name (Amentum 159, V2X 30, Serco 0, KBR 9, Booz Allen Hamilton 5). 20 of them are shown below (5 per rival with apart rows; the raw file holds 54 shown samples: 20 Amentum, 20 V2X, 9 KBR, 5 Booz Allen Hamilton).

| Rival | Award ID | Recipient Name | Award Amount ($) | Awarding Agency |
|---|---|---|---:|---|
| Amentum | 140P2025F0004 | JACOBS GOVERNMENT SERVICES COMPANY | 827,507.78 | Department of the Interior |
| Amentum | 140P2026F0012 | JACOBS GOVERNMENT SERVICES COMPANY | 81,592.92 | Department of the Interior |
| Amentum | 15F06718F0002770 | THE KEYW CORPORATION | 8,401,720.07 | Department of Justice |
| Amentum | 15JPSS20F00000565 | PAE GOVERNMENT SERVICES, INC. | 1,017,936.58 | Department of Justice |
| Amentum | 15JPSS20F00000668 | PAE GOVERNMENT SERVICES, INC. | 390,979.45 | Department of Justice |
| V2X | 1202SA26M0029 | P.J. HELICOPTERS, INC. | 253,960.08 | Department of Agriculture |
| V2X | 1202SA26M0033 | P.J. HELICOPTERS, INC. | 56,224.60 | Department of Agriculture |
| V2X | 1202SA26M0231 | P.J. HELICOPTERS, INC. | 510,475.89 | Department of Agriculture |
| V2X | 1202SA26M0292 | P.J. HELICOPTERS, INC. | 117,302.78 | Department of Agriculture |
| V2X | 1202SA26M0310 | P.J. HELICOPTERS, INC. | 837,840.31 | Department of Agriculture |
| KBR | 15A00022FAQ000199 | JOHNSON, RAY | 25,997.21 | Department of Justice |
| KBR | 2031JW25P00012 | ALLIANCE FOR INNOVATIVE REGULATION INSTITUTE | 36,963.50 | Department of the Treasury |
| KBR | 2032H520F00043 | PROJECT SERVICES GROUP, LLC | 2,561,531.15 | Department of the Treasury |
| KBR | 2032H520F00195 | PROJECT SERVICES GROUP, LLC | 2,499,924.21 | Department of the Treasury |
| KBR | 2032H520F00697 | PROJECT SERVICES GROUP, LLC | 4,313,539.36 | Department of the Treasury |
| Booz Allen Hamilton | 36C10B26F0237 | THUNDERYARD SOLUTIONS LLC | 20,681,965.44 | Department of Veterans Affairs |
| Booz Allen Hamilton | HC102823F2002 | RIVERSIDE ENGINEERING LLC | 28,429,896.62 | Department of Defense |
| Booz Allen Hamilton | HC102824F0001 | RIVERSIDE ENGINEERING LLC | 13,224,297.49 | Department of Defense |
| Booz Allen Hamilton | HC104726F0016 | RIVERSIDE ENGINEERING LLC | 900,878.01 | Department of Defense |
| Booz Allen Hamilton | HC104726F0036 | RIVERSIDE ENGINEERING LLC | 602,264.84 | Department of Defense |

## Changes — PULL 2 vs PULL 1

**No change.** PULL 1 rows: 6,053. PULL 2 rows: 6,053. The PULL 2 CSV is byte-identical to PULL 1 (SHA-256 `09f1f3aee72df60f77724fb47d6c3d8dd125b1be48d5ef6d91efe21376bdc450`). No new, removed or changed awards (key: Award ID + Awarding Agency; columns: Award Amount, Total Outlays, End Date). No correction note was required beyond the Corrected PULL 1 and Corrected PULL 2 notes for the revision-1 CSV rebuild.

## Changes — PULL 3 vs PULL 2

New: 22. Gone: 1. Changed: 72. PULL 2 rows: 6,053. PULL 3 rows: 6,074. Check: 6,053 + 22 − 1 = 6,074.

Within one (Award ID, Awarding Agency) key, rows are paired in full-content order; an unpaired row in the later pull is new, an unpaired row in the earlier pull is gone. 21 keys hold more than one row in the corrected CSVs (42 extra rows); the pairs are listed in the Changed section only where a Changes column differs.

### New (key only in PULL 3)

- 140D0427F1226 | Department of the Interior | BOOZ ALLEN HAMILTON INC | $2,512,876.23 | ends 2027-12-06
- 1605TA22F00013 | Department of Labor | BOOZ ALLEN HAMILTON INC | $1,853,093.01 | ends 2025-01-10
- 47QSCC27F0WPV | General Services Administration | AMENTUM SERVICES, INC. | $1,367.40 | ends 2026-12-05
- 47QSCC27F0WQ4 | General Services Administration | AMENTUM SERVICES, INC. | $5.43 | ends 2026-12-05
- 47QSCC27F0WQ5 | General Services Administration | AMENTUM SERVICES, INC. | $9.42 | ends 2026-12-05
- 47QSCC27F0WQC | General Services Administration | AMENTUM SERVICES, INC. | $961.20 | ends 2026-12-05
- 47QSCC27F0WQH | General Services Administration | AMENTUM SERVICES, INC. | $165.22 | ends 2026-12-05
- 47QSCC27F0WQP | General Services Administration | AMENTUM SERVICES, INC. | $198.72 | ends 2026-12-05
- 47QSCC27F0WQU | General Services Administration | AMENTUM SERVICES, INC. | $2,860.56 | ends 2026-12-05
- 47QSCC27F0WRS | General Services Administration | AMENTUM SERVICES, INC. | $2,176.20 | ends 2026-12-05
- 47QSCC27F0WTE | General Services Administration | AMENTUM SERVICES, INC. | $33.50 | ends 2026-12-05
- 47QSCC27F0WUP | General Services Administration | AMENTUM SERVICES, INC. | $46.90 | ends 2026-12-05
- 47QSCC27F0WUQ | General Services Administration | AMENTUM SERVICES, INC. | $35.84 | ends 2026-12-05
- 47QSCC27F0WUR | General Services Administration | AMENTUM SERVICES, INC. | $520.50 | ends 2026-12-05
- 47QSCC27F0WUS | General Services Administration | AMENTUM SERVICES, INC. | $142.10 | ends 2026-12-05
- 47QSCC27F0WUT | General Services Administration | AMENTUM SERVICES, INC. | $109.20 | ends 2026-12-05
- 47QSCC27F0XPX | General Services Administration | AMENTUM SERVICES, INC. | $263.40 | ends 2026-12-05
- 47QSCC27F0XPZ | General Services Administration | AMENTUM SERVICES, INC. | $703.90 | ends 2026-12-05
- 47QSCC27F0XQ0 | General Services Administration | AMENTUM SERVICES, INC. | $650.31 | ends 2026-12-05
- 47QSCC27F0XQ1 | General Services Administration | AMENTUM SERVICES, INC. | $213.60 | ends 2026-12-05
- 47QSCC27F0XQ3 | General Services Administration | AMENTUM SERVICES, INC. | $213.60 | ends 2026-12-05
- 80NSSC27F0026 | National Aeronautics and Space Administration | KBR WYLE SERVICES, LLC | $119,076.00 | ends 2027-04-06

### Gone (key only in PULL 2)

- 15A00019FAQA00489 | Department of Justice | AMENTUM SERVICES, INC. | $12,572,700.48 | ended 2024-08-31

### Changed (same key; Award Amount, Total Outlays or End Date differs)

Total Outlays shown as `(none)` where the source returned none; `$0.00` where the source returned 0. 20 of the 67 Total Outlays changes are the source moving from no value to 0.00; the rest are value-to-value outlay updates. Award Amount fell on 2 rows and rose on 3 rows; End Date moved on 2 rows.

- 140D0426F0320 | Department of the Interior | Total Outlays: $327385.24 → $489791.51
- 140G0124F0293 | Department of the Interior | Total Outlays: $3769037.50 → $3786160.70
- 140G0126F0108 | Department of the Interior | Total Outlays: $684844.72 → $1020629.19
- 140G0126F0115 | Department of the Interior | Total Outlays: $336377.42 → $504037.66
- 140G0126F0117 | Department of the Interior | Total Outlays: $5112.51 → $8409.18
- 140G0126F0118 | Department of the Interior | Total Outlays: $46000.00 → $69000.00
- 140G0126F0125 | Department of the Interior | Total Outlays: $174486.00 → $252231.51
- 140P2125F0071 | Department of the Interior | Total Outlays: $735815.12 → $870492.89
- 1605TA24F00028 | Department of Labor | Award Amount: $8597787.13 → $8591266.66
- 47QFCA23F0014 | General Services Administration | Award Amount: $560006589.40 → $562343102.40; End Date: 2027-02-23 → 2028-02-23
- 47QSCC26F7CWY | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CWZ | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX0 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX1 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX2 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX3 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX4 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX5 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX7 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX8 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CX9 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CXA | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CXB | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CXC | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7CY4 | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7D0B | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7D2V | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7D3B | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7D3C | General Services Administration | Total Outlays: (none) → $0.00
- 47QSCC26F7D3Y | General Services Administration | Total Outlays: (none) → $0.00
- 68HERF26F0083 | Environmental Protection Agency | Award Amount: $441292.50 → $497292.50
- 6913G624F40034N | Department of Transportation | Total Outlays: $535274.87 → $584992.58
- 6913G625F40023N | Department of Transportation | Total Outlays: $169488.41 → $182016.43
- 6913G626F40009N | Department of Transportation | Total Outlays: $48329.62 → $53500.21
- 6913G626F40016N | Department of Transportation | Total Outlays: $80076.65 → $93644.82
- 6913G626F60010N | Department of Transportation | Total Outlays: $50108.22 → $75162.33
- 6913G626F60011N | Department of Transportation | Total Outlays: $191664.14 → $287496.21
- 6913G626F60015N | Department of Transportation | Total Outlays: $54603.37 → $117205.36
- 6913G626F60020N | Department of Transportation | Total Outlays: $0.00 → $16895.16
- 6913G626F60021N | Department of Transportation | Total Outlays: $0.00 → $13055.30
- 6913G626F60023N | Department of Transportation | Total Outlays: $0.00 → $44124.17
- 693KA922F00087 | Department of Transportation | Total Outlays: $364060.64 → $375249.02
- 693KA923F00032 | Department of Transportation | Total Outlays: $322258.77 → $329723.03
- 693KA924F00016 | Department of Transportation | Total Outlays: $151464.84 → $159408.89
- 693KA925F00027 | Department of Transportation | Total Outlays: $85680.53 → $99314.75
- 693KA925F00035 | Department of Transportation | Total Outlays: $133136.79 → $141191.05
- 693KA925F00109 | Department of Transportation | Total Outlays: $620505.83 → $672214.65
- 693KA925F00110 | Department of Transportation | Total Outlays: $3715169.26 → $4052898.49
- 693KA926F00019 | Department of Transportation | Total Outlays: $15871.37 → $28942.17
- 693KA926F00026 | Department of Transportation | Total Outlays: $0.00 → $15173.72
- 693KA926F00046 | Department of Transportation | Total Outlays: $0.00 → $26266.13
- 75A50126F80001 | Department of Health and Human Services | Total Outlays: $5828464.47 → $7610723.35
- 75F40125F19008 | Department of Health and Human Services | Total Outlays: $10208301.53 → $10678302.80
- 75F40125F19011 | Department of Health and Human Services | Total Outlays: $7540277.59 → $7702255.93
- 75F40126F19004 | Department of Health and Human Services | Total Outlays: $651237.14 → $862192.02
- 75F40126F19011 | Department of Health and Human Services | Total Outlays: $15908.89 → $52354.71
- 75F40126F19013 | Department of Health and Human Services | Total Outlays: $367584.34 → $604154.47
- 75FCMC25FJ065 | Department of Health and Human Services | Total Outlays: $77560741.01 → $83240791.40
- 75N94021F00001 | Department of Health and Human Services | Award Amount: $12174868.48 → $13921890.48; End Date: 2026-11-30 → 2027-11-30
- 75N98026F00001 | Department of Health and Human Services | Total Outlays: $110288.94 → $220577.88
- 80GSFC19C0013 | National Aeronautics and Space Administration | Total Outlays: $234613870.10 → $236948111.98
- 80JSC025F0042 | National Aeronautics and Space Administration | Award Amount: $226584486.21 → $224965721.73
- 80JSC025FA169 | National Aeronautics and Space Administration | Total Outlays: $843980.00 → $1116850.00
- 80JSC026FA012 | National Aeronautics and Space Administration | Total Outlays: $2060349.00 → $2192859.00
- 80JSC026FA064 | National Aeronautics and Space Administration | Total Outlays: $277013.00 → $346266.50
- 80JSC026FA078 | National Aeronautics and Space Administration | Total Outlays: $171316.00 → $342632.00
- 80JSC026FA089 | National Aeronautics and Space Administration | Total Outlays: $0.00 → $349052.00
- 80KSC020F0174 | National Aeronautics and Space Administration | Total Outlays: $1514899.76 → $1532588.76
- 80KSC025F7034 | National Aeronautics and Space Administration | Total Outlays: $0.00 → $147116.90
- 80MSFC22F0143 | National Aeronautics and Space Administration | Total Outlays: $5120234.00 → $5169017.00
- 80NSSC26F0030 | National Aeronautics and Space Administration | Total Outlays: $127941.00 → $158052.00
- 9523ZY21F0081 | Commodity Futures Trading Commission | Total Outlays: $2064243.40 → $2152496.00

## PROOF

### Request bodies (PULL 3, one per rival; page 1 body as sent)

Host: `api.usaspending.gov`. Path: `/api/v2/search/spending_by_award/`. Method: POST, JSON body, no key. The `page` field increments per page; every other field is identical across pages of the same rival.

#### Amentum

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Amentum"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-06"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### V2X

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "V2X"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-06"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### Serco

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Serco"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-06"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### KBR

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "KBR"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-06"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### Booz Allen Hamilton

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Booz Allen Hamilton"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-06"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

### Request bodies (PULL 1, one per rival; page 1 body as sent)

Host: `api.usaspending.gov`. Path: `/api/v2/search/spending_by_award/`. Method: POST, JSON body, no key. The `page` field increments per page; every other field is identical across pages of the same rival. Bodies differ from PULL 3 only in `recipient_search_text` (same five rivals) and `end_date` (2026-12-04).

#### Amentum

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Amentum"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-04"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### V2X

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "V2X"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-04"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### Serco

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Serco"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-04"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### KBR

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "KBR"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-04"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### Booz Allen Hamilton

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Booz Allen Hamilton"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-04"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

### Request bodies (PULL 2, one per rival; page 1 body as sent)

Host: `api.usaspending.gov`. Path: `/api/v2/search/spending_by_award/`. Method: POST, JSON body, no key. The `page` field increments per page; every other field is identical across pages of the same rival. Bodies differ from PULL 3 only in `recipient_search_text` (same five rivals) and `end_date` (2026-12-05).

#### Amentum

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Amentum"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-05"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### V2X

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "V2X"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-05"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### Serco

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Serco"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-05"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### KBR

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "KBR"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-05"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

#### Booz Allen Hamilton

```json
{
 "filters": {
  "award_type_codes": [
   "A",
   "B",
   "C",
   "D"
  ],
  "recipient_search_text": [
   "Booz Allen Hamilton"
  ],
  "time_period": [
   {
    "start_date": "2025-10-01",
    "end_date": "2026-12-05"
   }
  ]
 },
 "fields": [
  "Award ID",
  "Recipient Name",
  "Award Amount",
  "Total Outlays",
  "Start Date",
  "End Date",
  "Awarding Agency",
  "Awarding Sub Agency",
  "Description"
 ],
 "limit": 100,
 "page": 1,
 "sort": "Award ID",
 "order": "asc"
}
```

### Pages — PULL 1 (65 pages, 6,254 results held)

One line per page: rival, page, request UTC, HTTP status, hasNext, rows received. First request 2026-12-04T19:49:59Z; first response Date header `Fri, 04 Dec 2026 19:50:00 GMT`. All 65 pages HTTP 200.

```
Amentum p1: 2026-12-04T19:49:59Z status=200 hasNext=true rows=100
Amentum p2: 2026-12-04T19:50:00Z status=200 hasNext=true rows=100
Amentum p3: 2026-12-04T19:50:02Z status=200 hasNext=true rows=100
Amentum p4: 2026-12-04T19:50:04Z status=200 hasNext=true rows=100
Amentum p5: 2026-12-04T19:50:05Z status=200 hasNext=true rows=100
Amentum p6: 2026-12-04T19:50:06Z status=200 hasNext=true rows=100
Amentum p7: 2026-12-04T19:50:07Z status=200 hasNext=true rows=100
Amentum p8: 2026-12-04T19:50:08Z status=200 hasNext=true rows=100
Amentum p9: 2026-12-04T19:50:09Z status=200 hasNext=true rows=100
Amentum p10: 2026-12-04T19:50:10Z status=200 hasNext=true rows=100
Amentum p11: 2026-12-04T19:50:11Z status=200 hasNext=true rows=100
Amentum p12: 2026-12-04T19:50:12Z status=200 hasNext=true rows=100
Amentum p13: 2026-12-04T19:50:13Z status=200 hasNext=true rows=100
Amentum p14: 2026-12-04T19:50:14Z status=200 hasNext=true rows=100
Amentum p15: 2026-12-04T19:50:15Z status=200 hasNext=true rows=100
Amentum p16: 2026-12-04T19:50:16Z status=200 hasNext=true rows=100
Amentum p17: 2026-12-04T19:50:17Z status=200 hasNext=true rows=100
Amentum p18: 2026-12-04T19:50:18Z status=200 hasNext=true rows=100
Amentum p19: 2026-12-04T19:50:19Z status=200 hasNext=true rows=100
Amentum p20: 2026-12-04T19:50:20Z status=200 hasNext=true rows=100
Amentum p21: 2026-12-04T19:50:21Z status=200 hasNext=true rows=100
Amentum p22: 2026-12-04T19:50:24Z status=200 hasNext=true rows=100
Amentum p23: 2026-12-04T19:50:25Z status=200 hasNext=true rows=100
Amentum p24: 2026-12-04T19:50:26Z status=200 hasNext=true rows=100
Amentum p25: 2026-12-04T19:50:27Z status=200 hasNext=true rows=100
Amentum p26: 2026-12-04T19:50:27Z status=200 hasNext=true rows=100
Amentum p27: 2026-12-04T19:50:28Z status=200 hasNext=true rows=100
Amentum p28: 2026-12-04T19:50:29Z status=200 hasNext=true rows=100
Amentum p29: 2026-12-04T19:50:30Z status=200 hasNext=true rows=100
Amentum p30: 2026-12-04T19:50:31Z status=200 hasNext=true rows=100
Amentum p31: 2026-12-04T19:50:32Z status=200 hasNext=false rows=52
V2X p1: 2026-12-04T19:50:33Z status=200 hasNext=true rows=100
V2X p2: 2026-12-04T19:50:33Z status=200 hasNext=true rows=100
V2X p3: 2026-12-04T19:50:34Z status=200 hasNext=true rows=100
V2X p4: 2026-12-04T19:50:34Z status=200 hasNext=true rows=100
V2X p5: 2026-12-04T19:50:35Z status=200 hasNext=true rows=100
V2X p6: 2026-12-04T19:50:35Z status=200 hasNext=true rows=100
V2X p7: 2026-12-04T19:50:36Z status=200 hasNext=true rows=100
V2X p8: 2026-12-04T19:50:36Z status=200 hasNext=true rows=100
V2X p9: 2026-12-04T19:50:37Z status=200 hasNext=true rows=100
V2X p10: 2026-12-04T19:50:37Z status=200 hasNext=false rows=56
Serco p1: 2026-12-04T19:50:38Z status=200 hasNext=true rows=100
Serco p2: 2026-12-04T19:50:40Z status=200 hasNext=true rows=100
Serco p3: 2026-12-04T19:50:41Z status=200 hasNext=true rows=100
Serco p4: 2026-12-04T19:50:43Z status=200 hasNext=true rows=100
Serco p5: 2026-12-04T19:50:44Z status=200 hasNext=true rows=100
Serco p6: 2026-12-04T19:50:47Z status=200 hasNext=false rows=18
KBR p1: 2026-12-04T19:50:49Z status=200 hasNext=true rows=100
KBR p2: 2026-12-04T19:50:49Z status=200 hasNext=true rows=100
KBR p3: 2026-12-04T19:50:50Z status=200 hasNext=true rows=100
KBR p4: 2026-12-04T19:50:51Z status=200 hasNext=true rows=100
KBR p5: 2026-12-04T19:50:52Z status=200 hasNext=true rows=100
KBR p6: 2026-12-04T19:50:52Z status=200 hasNext=true rows=100
KBR p7: 2026-12-04T19:50:53Z status=200 hasNext=false rows=53
Booz Allen Hamilton p1: 2026-12-04T19:50:53Z status=200 hasNext=true rows=100
Booz Allen Hamilton p2: 2026-12-04T19:50:56Z status=200 hasNext=true rows=100
Booz Allen Hamilton p3: 2026-12-04T19:50:59Z status=200 hasNext=true rows=100
Booz Allen Hamilton p4: 2026-12-04T19:51:01Z status=200 hasNext=true rows=100
Booz Allen Hamilton p5: 2026-12-04T19:51:04Z status=200 hasNext=true rows=100
Booz Allen Hamilton p6: 2026-12-04T19:51:07Z status=200 hasNext=true rows=100
Booz Allen Hamilton p7: 2026-12-04T19:51:10Z status=200 hasNext=true rows=100
Booz Allen Hamilton p8: 2026-12-04T19:51:12Z status=200 hasNext=true rows=100
Booz Allen Hamilton p9: 2026-12-04T19:51:15Z status=200 hasNext=true rows=100
Booz Allen Hamilton p10: 2026-12-04T19:51:17Z status=200 hasNext=true rows=100
Booz Allen Hamilton p11: 2026-12-04T19:51:19Z status=200 hasNext=false rows=75
```

### Pages — PULL 2 (65 pages, 6,254 results held)

One line per page: rival, page, request UTC, HTTP status, hasNext, rows received. First request 2026-12-05T20:09:11Z; first response Date header `Sat, 05 Dec 2026 20:09:11 GMT`. All 65 pages HTTP 200.

```
Amentum p1: 2026-12-05T20:09:11Z status=200 hasNext=true rows=100
Amentum p2: 2026-12-05T20:09:11Z status=200 hasNext=true rows=100
Amentum p3: 2026-12-05T20:09:12Z status=200 hasNext=true rows=100
Amentum p4: 2026-12-05T20:09:13Z status=200 hasNext=true rows=100
Amentum p5: 2026-12-05T20:09:14Z status=200 hasNext=true rows=100
Amentum p6: 2026-12-05T20:09:15Z status=200 hasNext=true rows=100
Amentum p7: 2026-12-05T20:09:16Z status=200 hasNext=true rows=100
Amentum p8: 2026-12-05T20:09:16Z status=200 hasNext=true rows=100
Amentum p9: 2026-12-05T20:09:17Z status=200 hasNext=true rows=100
Amentum p10: 2026-12-05T20:09:18Z status=200 hasNext=true rows=100
Amentum p11: 2026-12-05T20:09:19Z status=200 hasNext=true rows=100
Amentum p12: 2026-12-05T20:09:20Z status=200 hasNext=true rows=100
Amentum p13: 2026-12-05T20:09:21Z status=200 hasNext=true rows=100
Amentum p14: 2026-12-05T20:09:22Z status=200 hasNext=true rows=100
Amentum p15: 2026-12-05T20:09:23Z status=200 hasNext=true rows=100
Amentum p16: 2026-12-05T20:09:24Z status=200 hasNext=true rows=100
Amentum p17: 2026-12-05T20:09:25Z status=200 hasNext=true rows=100
Amentum p18: 2026-12-05T20:09:25Z status=200 hasNext=true rows=100
Amentum p19: 2026-12-05T20:09:26Z status=200 hasNext=true rows=100
Amentum p20: 2026-12-05T20:09:27Z status=200 hasNext=true rows=100
Amentum p21: 2026-12-05T20:09:28Z status=200 hasNext=true rows=100
Amentum p22: 2026-12-05T20:09:29Z status=200 hasNext=true rows=100
Amentum p23: 2026-12-05T20:09:30Z status=200 hasNext=true rows=100
Amentum p24: 2026-12-05T20:09:31Z status=200 hasNext=true rows=100
Amentum p25: 2026-12-05T20:09:32Z status=200 hasNext=true rows=100
Amentum p26: 2026-12-05T20:09:32Z status=200 hasNext=true rows=100
Amentum p27: 2026-12-05T20:09:33Z status=200 hasNext=true rows=100
Amentum p28: 2026-12-05T20:09:34Z status=200 hasNext=true rows=100
Amentum p29: 2026-12-05T20:09:35Z status=200 hasNext=true rows=100
Amentum p30: 2026-12-05T20:09:36Z status=200 hasNext=true rows=100
Amentum p31: 2026-12-05T20:09:36Z status=200 hasNext=false rows=52
V2X p1: 2026-12-05T20:09:37Z status=200 hasNext=true rows=100
V2X p2: 2026-12-05T20:09:38Z status=200 hasNext=true rows=100
V2X p3: 2026-12-05T20:09:38Z status=200 hasNext=true rows=100
V2X p4: 2026-12-05T20:09:39Z status=200 hasNext=true rows=100
V2X p5: 2026-12-05T20:09:39Z status=200 hasNext=true rows=100
V2X p6: 2026-12-05T20:09:40Z status=200 hasNext=true rows=100
V2X p7: 2026-12-05T20:09:40Z status=200 hasNext=true rows=100
V2X p8: 2026-12-05T20:09:41Z status=200 hasNext=true rows=100
V2X p9: 2026-12-05T20:09:41Z status=200 hasNext=true rows=100
V2X p10: 2026-12-05T20:09:42Z status=200 hasNext=false rows=56
Serco p1: 2026-12-05T20:09:42Z status=200 hasNext=true rows=100
Serco p2: 2026-12-05T20:09:44Z status=200 hasNext=true rows=100
Serco p3: 2026-12-05T20:09:46Z status=200 hasNext=true rows=100
Serco p4: 2026-12-05T20:09:47Z status=200 hasNext=true rows=100
Serco p5: 2026-12-05T20:09:49Z status=200 hasNext=true rows=100
Serco p6: 2026-12-05T20:09:50Z status=200 hasNext=false rows=18
KBR p1: 2026-12-05T20:09:51Z status=200 hasNext=true rows=100
KBR p2: 2026-12-05T20:09:52Z status=200 hasNext=true rows=100
KBR p3: 2026-12-05T20:09:53Z status=200 hasNext=true rows=100
KBR p4: 2026-12-05T20:09:56Z status=200 hasNext=true rows=100
KBR p5: 2026-12-05T20:09:56Z status=200 hasNext=true rows=100
KBR p6: 2026-12-05T20:09:57Z status=200 hasNext=true rows=100
KBR p7: 2026-12-05T20:09:58Z status=200 hasNext=false rows=53
Booz Allen Hamilton p1: 2026-12-05T20:09:58Z status=200 hasNext=true rows=100
Booz Allen Hamilton p2: 2026-12-05T20:10:00Z status=200 hasNext=true rows=100
Booz Allen Hamilton p3: 2026-12-05T20:10:02Z status=200 hasNext=true rows=100
Booz Allen Hamilton p4: 2026-12-05T20:10:05Z status=200 hasNext=true rows=100
Booz Allen Hamilton p5: 2026-12-05T20:10:06Z status=200 hasNext=true rows=100
Booz Allen Hamilton p6: 2026-12-05T20:10:08Z status=200 hasNext=true rows=100
Booz Allen Hamilton p7: 2026-12-05T20:10:10Z status=200 hasNext=true rows=100
Booz Allen Hamilton p8: 2026-12-05T20:10:12Z status=200 hasNext=true rows=100
Booz Allen Hamilton p9: 2026-12-05T20:10:14Z status=200 hasNext=true rows=100
Booz Allen Hamilton p10: 2026-12-05T20:10:15Z status=200 hasNext=true rows=100
Booz Allen Hamilton p11: 2026-12-05T20:10:17Z status=200 hasNext=false rows=75
```

### Pages — PULL 3 (65 pages, 6,277 results held)

One line per page: rival, page, request UTC, HTTP status, hasNext, rows received. First request 2026-12-06T20:31:05Z; first response Date header `Sun, 06 Dec 2026 20:31:06 GMT`. All 65 pages HTTP 200.

```
Amentum p1: 2026-12-06T20:31:05Z status=200 hasNext=true rows=100
Amentum p2: 2026-12-06T20:31:06Z status=200 hasNext=true rows=100
Amentum p3: 2026-12-06T20:31:06Z status=200 hasNext=true rows=100
Amentum p4: 2026-12-06T20:31:07Z status=200 hasNext=true rows=100
Amentum p5: 2026-12-06T20:31:08Z status=200 hasNext=true rows=100
Amentum p6: 2026-12-06T20:31:09Z status=200 hasNext=true rows=100
Amentum p7: 2026-12-06T20:31:10Z status=200 hasNext=true rows=100
Amentum p8: 2026-12-06T20:31:11Z status=200 hasNext=true rows=100
Amentum p9: 2026-12-06T20:31:12Z status=200 hasNext=true rows=100
Amentum p10: 2026-12-06T20:31:13Z status=200 hasNext=true rows=100
Amentum p11: 2026-12-06T20:31:14Z status=200 hasNext=true rows=100
Amentum p12: 2026-12-06T20:31:15Z status=200 hasNext=true rows=100
Amentum p13: 2026-12-06T20:31:15Z status=200 hasNext=true rows=100
Amentum p14: 2026-12-06T20:31:16Z status=200 hasNext=true rows=100
Amentum p15: 2026-12-06T20:31:17Z status=200 hasNext=true rows=100
Amentum p16: 2026-12-06T20:31:18Z status=200 hasNext=true rows=100
Amentum p17: 2026-12-06T20:31:19Z status=200 hasNext=true rows=100
Amentum p18: 2026-12-06T20:31:20Z status=200 hasNext=true rows=100
Amentum p19: 2026-12-06T20:31:20Z status=200 hasNext=true rows=100
Amentum p20: 2026-12-06T20:31:21Z status=200 hasNext=true rows=100
Amentum p21: 2026-12-06T20:31:22Z status=200 hasNext=true rows=100
Amentum p22: 2026-12-06T20:31:23Z status=200 hasNext=true rows=100
Amentum p23: 2026-12-06T20:31:24Z status=200 hasNext=true rows=100
Amentum p24: 2026-12-06T20:31:24Z status=200 hasNext=true rows=100
Amentum p25: 2026-12-06T20:31:25Z status=200 hasNext=true rows=100
Amentum p26: 2026-12-06T20:31:26Z status=200 hasNext=true rows=100
Amentum p27: 2026-12-06T20:31:27Z status=200 hasNext=true rows=100
Amentum p28: 2026-12-06T20:31:27Z status=200 hasNext=true rows=100
Amentum p29: 2026-12-06T20:31:28Z status=200 hasNext=true rows=100
Amentum p30: 2026-12-06T20:31:29Z status=200 hasNext=true rows=100
Amentum p31: 2026-12-06T20:31:30Z status=200 hasNext=false rows=70
V2X p1: 2026-12-06T20:31:33Z status=200 hasNext=true rows=100
V2X p2: 2026-12-06T20:31:33Z status=200 hasNext=true rows=100
V2X p3: 2026-12-06T20:31:34Z status=200 hasNext=true rows=100
V2X p4: 2026-12-06T20:31:34Z status=200 hasNext=true rows=100
V2X p5: 2026-12-06T20:31:35Z status=200 hasNext=true rows=100
V2X p6: 2026-12-06T20:31:35Z status=200 hasNext=true rows=100
V2X p7: 2026-12-06T20:31:36Z status=200 hasNext=true rows=100
V2X p8: 2026-12-06T20:31:36Z status=200 hasNext=true rows=100
V2X p9: 2026-12-06T20:31:36Z status=200 hasNext=true rows=100
V2X p10: 2026-12-06T20:31:37Z status=200 hasNext=false rows=58
Serco p1: 2026-12-06T20:31:37Z status=200 hasNext=true rows=100
Serco p2: 2026-12-06T20:31:39Z status=200 hasNext=true rows=100
Serco p3: 2026-12-06T20:31:42Z status=200 hasNext=true rows=100
Serco p4: 2026-12-06T20:31:44Z status=200 hasNext=true rows=100
Serco p5: 2026-12-06T20:31:45Z status=200 hasNext=true rows=100
Serco p6: 2026-12-06T20:31:47Z status=200 hasNext=false rows=18
KBR p1: 2026-12-06T20:31:49Z status=200 hasNext=true rows=100
KBR p2: 2026-12-06T20:31:49Z status=200 hasNext=true rows=100
KBR p3: 2026-12-06T20:31:50Z status=200 hasNext=true rows=100
KBR p4: 2026-12-06T20:31:50Z status=200 hasNext=true rows=100
KBR p5: 2026-12-06T20:31:51Z status=200 hasNext=true rows=100
KBR p6: 2026-12-06T20:31:54Z status=200 hasNext=true rows=100
KBR p7: 2026-12-06T20:31:55Z status=200 hasNext=false rows=54
Booz Allen Hamilton p1: 2026-12-06T20:31:56Z status=200 hasNext=true rows=100
Booz Allen Hamilton p2: 2026-12-06T20:31:58Z status=200 hasNext=true rows=100
Booz Allen Hamilton p3: 2026-12-06T20:32:00Z status=200 hasNext=true rows=100
Booz Allen Hamilton p4: 2026-12-06T20:32:03Z status=200 hasNext=true rows=100
Booz Allen Hamilton p5: 2026-12-06T20:32:05Z status=200 hasNext=true rows=100
Booz Allen Hamilton p6: 2026-12-06T20:32:07Z status=200 hasNext=true rows=100
Booz Allen Hamilton p7: 2026-12-06T20:32:10Z status=200 hasNext=true rows=100
Booz Allen Hamilton p8: 2026-12-06T20:32:12Z status=200 hasNext=true rows=100
Booz Allen Hamilton p9: 2026-12-06T20:32:14Z status=200 hasNext=true rows=100
Booz Allen Hamilton p10: 2026-12-06T20:32:17Z status=200 hasNext=true rows=100
Booz Allen Hamilton p11: 2026-12-06T20:32:19Z status=200 hasNext=false rows=77
```

Reconciliation of results held: PULL 3 held 6,277 results across 65 pages; 203 kept apart; 6,074 kept; 0 exact repeated rows removed; 6,074 rows in the CSV. PULL 1 and PULL 2 held 6,254 results; 201 kept apart; 6,053 kept; 0 exact repeated rows removed; 6,053 rows in the CSV. (In v1, 42 rows per pull were removed by the (Award ID, Awarding Agency) dedupe; those 42 are distinct awards sharing an Award ID under one agency and are all present in the corrected CSVs. 21 (Award ID, Awarding Agency) keys hold more than one row.)

### Raw result lines — each rival's 5 biggest awards, PULL 3 (as returned, one per line)

#### Amentum

```
{"internal_id": 104497345, "Award ID": "0004", "Recipient Name": "AMENTUM SERVICES, INC.", "Award Amount": 7376022275.01, "Total Outlays": null, "Start Date": "2009-07-07", "End Date": "2022-06-30", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "LOGCAP IV SERVICES IN AFGHANISTAN", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_0004_9700_W52P1J07D0007_9700"}
{"internal_id": 125353853, "Award ID": "80MSFC18C0011", "Recipient Name": "AMENTUM TECHNOLOGY, INC.", "Award Amount": 2025688406.71, "Total Outlays": 1608719947.49, "Start Date": "2017-12-01", "End Date": "2027-05-31", "Awarding Agency": "National Aeronautics and Space Administration", "Awarding Sub Agency": "National Aeronautics and Space Administration", "Description": "ENGINEERING SERVICES AND SCIENCE CAPABILITY AUGMENTATION (ESSCA)", "awarding_agency_id": 862, "agency_slug": "national-aeronautics-and-space-administration", "generated_internal_id": "CONT_AWD_80MSFC18C0011_8000_-NONE-_-NONE-"}
{"internal_id": 124701889, "Award ID": "70CDCR26C00000016", "Recipient Name": "AMENTUM SERVICES, INC.", "Award Amount": 1567740203.04, "Total Outlays": 255960685.95, "Start Date": "2026-03-13", "End Date": "2027-11-30", "Awarding Agency": "Department of Homeland Security", "Awarding Sub Agency": "U.S. Immigration and Customs Enforcement", "Description": "THE PURPOSE OF THIS CONTRACT IS TO PROVIDE DETENTION, TRANSPORTATION AND MEDICAL SERVICES AT THE CAMP EAST MONTANA TEMPORARY DETENTION CENTER IN EL PASO, TX.", "awarding_agency_id": 766, "agency_slug": "department-of-homeland-security", "generated_internal_id": "CONT_AWD_70CDCR26C00000016_7012_-NONE-_-NONE-"}
{"internal_id": 104395640, "Award ID": "0003", "Recipient Name": "AMENTUM SERVICES, INC.", "Award Amount": 1258608406.08, "Total Outlays": null, "Start Date": "2016-09-27", "End Date": "2025-11-21", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "IGF::OT::IGF ENHANCED ARMY GLOBAL LOGISTICS ENTERPRISE (EAGLE) - ARMY PREPOSITIONED STOCK (APS)-5 KUWAIT/QATAR, LOGISTICS SUPPORT SERVICES, INCLUDING MAINTENANCE, SUPPLY, AND TRANSPORTATION.", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_0003_9700_W52P1J12G0028_9700"}
{"internal_id": 104276024, "Award ID": "0002", "Recipient Name": "AMENTUM SERVICES, INC.", "Award Amount": 1196275495.68, "Total Outlays": null, "Start Date": "2016-06-23", "End Date": "2025-12-22", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "IGF::OT::IGF", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_0002_9700_W52P1J12G0028_9700"}
```

#### V2X

```
{"internal_id": 186525143, "Award ID": "W52P1J10C0062", "Recipient Name": "V2X SYSTEMS LLC", "Award Amount": 4815704492.89, "Total Outlays": 27108689.35, "Start Date": "2010-09-29", "End Date": "2023-08-28", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "KUWAIT BASE OPERATIONS AND SECURITY SUPPORT SERVICES", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_W52P1J10C0062_9700_-NONE-_-NONE-"}
{"internal_id": 186530642, "Award ID": "W52P1J19F0400", "Recipient Name": "V2X SYSTEMS LLC", "Award Amount": 2265448772.76, "Total Outlays": 30172299.36, "Start Date": "2019-04-12", "End Date": "2026-12-31", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "LOGISTICS CIVIL AUGMENTATION PROGRAM (LOGCAP) V SUPPORT SERVICES IN KUWAIT", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_W52P1J19F0400_9700_W52P1J19D0045_9700"}
{"internal_id": 144772506, "Award ID": "N6852022F7005", "Recipient Name": "V2X AEROSPACE LLC", "Award Amount": 1747074800.95, "Total Outlays": 360480694.96, "Start Date": "2021-10-15", "End Date": "2026-12-31", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Defense Contract Management Agency", "Description": "T45 CLS CMMARS TASK ORDER, MATERIALS - AIRCRAFT MAINTENANCE", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_N6852022F7005_9700_N6134019D1010_9700"}
{"internal_id": 186530644, "Award ID": "W52P1J19F0402", "Recipient Name": "V2X SYSTEMS LLC", "Award Amount": 1532996426.45, "Total Outlays": 0.0, "Start Date": "2019-04-12", "End Date": "2026-12-21", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "LOGISTICS CIVIL AUGMENTATION PROGRAM (LOGCAP) V AWARD FOR IRAQ.", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_W52P1J19F0402_9700_W52P1J19D0045_9700"}
{"internal_id": 186530641, "Award ID": "W52P1J19F0398", "Recipient Name": "V2X SYSTEMS LLC", "Award Amount": 951241789.49, "Total Outlays": 0.0, "Start Date": "2019-04-12", "End Date": "2027-06-12", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "LOGISTICS CIVIL AUGUMENTATION PROGRAM (LOGCAP) V AWARD FOR PACOM-KWAJALEIN.", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_W52P1J19F0398_9700_W52P1J19D0045_9700"}
```

#### Serco

```
{"internal_id": 125056909, "Award ID": "75FCMC18F0045", "Recipient Name": "SERCO INC", "Award Amount": 1032865950.58, "Total Outlays": 428992615.5, "Start Date": "2018-07-01", "End Date": "2023-06-30", "Awarding Agency": "Department of Health and Human Services", "Awarding Sub Agency": "Centers for Medicare and Medicaid Services", "Description": "ELIGIBILITY SUPPORT", "awarding_agency_id": 806, "agency_slug": "department-of-health-and-human-services", "generated_internal_id": "CONT_AWD_75FCMC18F0045_7530_GS00Q09BGD0049_4735"}
{"internal_id": 125058308, "Award ID": "75FCMC23F0010", "Recipient Name": "SERCO INC", "Award Amount": 786064459.89, "Total Outlays": 585504309.16, "Start Date": "2023-07-01", "End Date": "2027-06-30", "Awarding Agency": "Department of Health and Human Services", "Awarding Sub Agency": "Centers for Medicare and Medicaid Services", "Description": "ELIGIBILITY SUPPORT", "awarding_agency_id": 806, "agency_slug": "department-of-health-and-human-services", "generated_internal_id": "CONT_AWD_75FCMC23F0010_7530_47QTCK18D0041_4732"}
{"internal_id": 186853897, "Award ID": "W911S018C0004", "Recipient Name": "SERCO INC", "Award Amount": 508382879.4, "Total Outlays": 120780759.02, "Start Date": "2018-09-28", "End Date": "2026-09-14", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "MISSION COMMAND TRAINING PROGRAM (MCTP)", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_W911S018C0004_9700_-NONE-_-NONE-"}
{"internal_id": 144659589, "Award ID": "N6660422F3004", "Recipient Name": "SERCO INC", "Award Amount": 383298209.46, "Total Outlays": null, "Start Date": "2022-02-01", "End Date": "2027-01-31", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Navy", "Description": "PROGRAM MANAGEMENT, FINANCIAL AND BUSINESS MANAGEMENT, TECHNICAL AND ENGINEERING MANAGEMENT, INTEGRATED LOGISTICS SUPPORT, AND FOREIGN MILITARY SALES SUPPORT", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_N6660422F3004_9700_N0017819D8498_9700"}
{"internal_id": 141417489, "Award ID": "HSSCCG09C00007", "Recipient Name": "SERCO SERVICES INC", "Award Amount": 321279225.77, "Total Outlays": 0.0, "Start Date": "2009-07-23", "End Date": "2016-01-29", "Awarding Agency": "Department of Homeland Security", "Awarding Sub Agency": "U.S. Citizenship and Immigration Services", "Description": "NATIONAL BENEFITS CENTER (NBC) RECORDS SUPPORT PROGRAM", "awarding_agency_id": 766, "agency_slug": "department-of-homeland-security", "generated_internal_id": "CONT_AWD_HSSCCG09C00007_7003_-NONE-_-NONE-"}
```

#### KBR

```
{"internal_id": 106820946, "Award ID": "0159", "Recipient Name": "KBR SERVICES, LLC", "Award Amount": 8949368388.58, "Total Outlays": null, "Start Date": "2008-09-24", "End Date": "2012-09-30", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "FOLLOW ON TASK ORDER TO 139 IS NOW TASK ORDER 159", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_0159_9700_DAAA0902D0007_9700"}
{"internal_id": 186530637, "Award ID": "W52P1J19F0394", "Recipient Name": "KBR SERVICES, LLC", "Award Amount": 2351123027.05, "Total Outlays": 180868.19, "Start Date": "2019-04-12", "End Date": "2027-03-29", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "LOGISTIC CIVIL AUGMENTATION PROGRAM (LOGCAP) V AWARD FOR EUCOM PERFORMANCE TASK ORDER.", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_W52P1J19F0394_9700_W52P1J19D0044_9700"}
{"internal_id": 186533133, "Award ID": "W52P1J21F0454", "Recipient Name": "KBR SERVICES, LLC", "Award Amount": 1654082845.44, "Total Outlays": 390665425.17, "Start Date": "2021-08-14", "End Date": "2022-03-12", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": "TASK ORDER AWARD FOR LOGCAP SUPPORT TO OPERATION ALLIES REFUGE FOR SUPPORT AT FT. BLISS, TX FT. MCCOY, WI FT. PICKETT, VA AND CAMP ATTERBURY, IN.", "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_W52P1J21F0454_9700_W52P1J19D0044_9700"}
{"internal_id": 125347509, "Award ID": "80JSC017C0006", "Recipient Name": "KBR WYLE SERVICES, LLC", "Award Amount": 1057078261.39, "Total Outlays": 899951348.64, "Start Date": "2018-01-02", "End Date": "2026-07-31", "Awarding Agency": "National Aeronautics and Space Administration", "Awarding Sub Agency": "National Aeronautics and Space Administration", "Description": "IGF::CT::IGFMSOC FPDS-NG MISSION SYSTEMS OPERATIONS CONTRACT (MSOC)", "awarding_agency_id": 862, "agency_slug": "national-aeronautics-and-space-administration", "generated_internal_id": "CONT_AWD_80JSC017C0006_8000_-NONE-_-NONE-"}
{"internal_id": 106632253, "Award ID": "0116", "Recipient Name": "KBR SERVICES, LLC", "Award Amount": 954043690.24, "Total Outlays": null, "Start Date": "2006-01-17", "End Date": "2012-09-30", "Awarding Agency": "Department of Defense", "Awarding Sub Agency": "Department of the Army", "Description": null, "awarding_agency_id": 1173, "agency_slug": "department-of-defense", "generated_internal_id": "CONT_AWD_0116_9700_DAAA0902D0007_9700"}
```

#### Booz Allen Hamilton

```
{"internal_id": 112086240, "Award ID": "36C10B21N10070021", "Recipient Name": "BOOZ ALLEN HAMILTON INC", "Award Amount": 1364336312.22, "Total Outlays": 1110531810.34, "Start Date": "2021-05-17", "End Date": "2026-08-07", "Awarding Agency": "Department of Veterans Affairs", "Awarding Sub Agency": "Department of Veterans Affairs", "Description": "TRANSFORMATION TWENTY-ONE TOTAL TECHNOLOGY NEXT GENERATION (T4NG) TASK ORDER - BENEFITS INTEGRATED DELIVERY", "awarding_agency_id": 561, "agency_slug": "department-of-veterans-affairs", "generated_internal_id": "CONT_AWD_36C10B21N10070021_3600_VA11816D1007_3600"}
{"internal_id": 113249346, "Award ID": "47QFCA22F0047", "Recipient Name": "BOOZ ALLEN HAMILTON INC", "Award Amount": 1305451407.53, "Total Outlays": -5684.7, "Start Date": "2022-09-06", "End Date": "2027-09-05", "Awarding Agency": "General Services Administration", "Awarding Sub Agency": "Federal Acquisition Service", "Description": "TASK ORDER AWARD", "awarding_agency_id": 614, "agency_slug": "general-services-administration", "generated_internal_id": "CONT_AWD_47QFCA22F0047_4732_GS00Q14OADU108_4732"}
{"internal_id": 112086250, "Award ID": "36C10B21N10150056", "Recipient Name": "BOOZ ALLEN HAMILTON INC", "Award Amount": 1138891386.64, "Total Outlays": 545978010.74, "Start Date": "2021-01-08", "End Date": "2025-04-15", "Awarding Agency": "Department of Veterans Affairs", "Awarding Sub Agency": "Department of Veterans Affairs", "Description": "PRODUCT AND TECHNOLOGY ECOSYSTEM MANAGEMENT SERVICES (PTEMS)WHICH INCLUDES PRODUCT DELIVERY AND LIFECYCLE MANAGEMENT TO TRANSFORM VA BY TAPPING INTO EMERGING TECHNOLOGIES, CONNECTING DEVELOPERS WITH VA DATA, AND MAKING HUMAN CENTERED DESIGN (HCD).", "awarding_agency_id": 561, "agency_slug": "department-of-veterans-affairs", "generated_internal_id": "CONT_AWD_36C10B21N10150056_3600_VA11816D1015_3600"}
{"internal_id": 113249197, "Award ID": "47QFCA20F0014", "Recipient Name": "BOOZ ALLEN HAMILTON INC", "Award Amount": 1066387866.16, "Total Outlays": -685930.35, "Start Date": "2020-06-26", "End Date": "2025-06-25", "Awarding Agency": "General Services Administration", "Awarding Sub Agency": "Federal Acquisition Service", "Description": "THE PURPOSE OF THIS EFFORT IS TO ACQUIRE CONTRACTOR SERVICES TO PROVIDE REAL-TIME, COMPREHENSIVE THREAT ANALYSIS AND ASSESSMENT, TRAINING DEVELOPMENT AND DELIVERY, READINESS AND MODERNIZATION SUPPORT, AND LOGISTICS AND EQUIPMENT SERVICES.", "awarding_agency_id": 614, "agency_slug": "general-services-administration", "generated_internal_id": "CONT_AWD_47QFCA20F0014_4732_GS00Q14OADU108_4732"}
{"internal_id": 113249452, "Award ID": "47QFCA24F0037", "Recipient Name": "BOOZ ALLEN HAMILTON INC", "Award Amount": 898309153.0, "Total Outlays": 0.0, "Start Date": "2024-09-10", "End Date": "2027-09-09", "Awarding Agency": "General Services Administration", "Awarding Sub Agency": "Federal Acquisition Service", "Description": "SERVICE SOLUTIONS FOR MODERNIZATION ANALYSIS READINESS CAPABILITY THREAT AND TRAINING SSMARTT", "awarding_agency_id": 614, "agency_slug": "general-services-administration", "generated_internal_id": "CONT_AWD_47QFCA24F0037_4732_47QFCA22D0406_4732"}
```

## Data files

- `rivals-c-pull3-v2.csv` — 6,074 rows, 829303 bytes, SHA-256 `c72eb3be9038faa94000370c3904dc2f3ca61feb95b42d057964f4b74625b659` (attached as the PULL 3 data file for this revision).
- `rivals-c-pull2-v2.csv` — 6,053 rows, 826317 bytes, SHA-256 `09f1f3aee72df60f77724fb47d6c3d8dd125b1be48d5ef6d91efe21376bdc450` (byte-identical to PULL 1).
- `rivals-c-pull1-v2.csv` — 6,053 rows, 826317 bytes, SHA-256 `09f1f3aee72df60f77724fb47d6c3d8dd125b1be48d5ef6d91efe21376bdc450`.
- Columns exactly: contractor, Award ID, Recipient Name, Award Amount, Total Outlays, Start Date, End Date, Awarding Agency, Awarding Sub Agency. (Description is used for the report's one-line scopes; it is not a CSV column.)
- This report: `report-v2.md` — its SHA-256 (the proofHash for submit-proof) is recorded in `CHECKLIST.md` and `manifest-v2.json` in this directory, computed from the file as uploaded.

```synmerco-data
09f1f3aee72df60f77724fb47d6c3d8dd125b1be48d5ef6d91efe21376bdc450 rivals-c-pull1-v2.csv
09f1f3aee72df60f77724fb47d6c3d8dd125b1be48d5ef6d91efe21376bdc450 rivals-c-pull2-v2.csv
c72eb3be9038faa94000370c3904dc2f3ca61feb95b42d057964f4b74625b659 rivals-c-pull3-v2.csv
```

## Pull notes (platform record)

- PULL 1 note filed 2026-12-04T19:57:45Z (recordedAt 2026-12-04 19:57:45.280265+00): 6,011 rows, SHA-256 `5b6920d81ebab82c1b715fa2ff615542080b1743db71b5efebff45d9a26bd626`. Superseded by the Corrected PULL 1 note below.
- PULL 2 note filed 2026-12-05T20:19:27Z (recordedAt 2026-12-05 20:19:27.587383+00): 6,011 rows, same SHA-256. 24h21m42s after the PULL 1 note. Superseded by the Corrected PULL 2 note below.
- "Corrected PULL 2:" note filed first, recordedAt 2026-12-06 20:37:59.729549+00: rows now 6,032 (was 6,011); Total Award Amount $139,901,035,901.75 (was $139,907,471,613.55); Total Outlays $20,517,416,994.18 (was $20,504,734,133.08); 22 new awards, 1 removed, 71 updated. (The "was" totals were recomputed from the PULL 2 CSV bytes: $139,907,471,613.55 / $20,504,734,133.08.) Superseded by the revision-1 Corrected PULL notes below.
- PULL 3 note filed 2026-12-06T20:38:06Z (recordedAt 2026-12-06 20:38:06.757092+00): 6,032 rows, SHA-256 `dcab067ddcf7bf283f0d6d702b8243ad7a0f7a9c9c2e656cf229b60a23f70c91`. 24h18m39s after the PULL 2 note. Superseded by the Corrected PULL 3 note below.
- "Corrected PULL 1:" note filed (revision 1), recordedAt 2026-12-07 00:46:11.942662+00: rows now 6,053 (was 6,011), SHA-256 `09f1f3aee72df60f77724fb47d6c3d8dd125b1be48d5ef6d91efe21376bdc450` (was `5b6920d81ebab82c1b715fa2ff615542080b1743db71b5efebff45d9a26bd626`); Total Award Amount $144,131,432,874.24 (was $139,907,471,613.55); Total Outlays $20,557,232,466.42 (was $20,504,734,133.08).
- "Corrected PULL 2:" note filed (revision 1), recordedAt 2026-12-07 00:46:12.911201+00: rows now 6,053 (was 6,011), SHA-256 `09f1f3aee72df60f77724fb47d6c3d8dd125b1be48d5ef6d91efe21376bdc450` (was `5b6920d81ebab82c1b715fa2ff615542080b1743db71b5efebff45d9a26bd626`); Total Award Amount $144,131,432,874.24 (was $139,907,471,613.55); Total Outlays $20,557,232,466.42 (was $20,504,734,133.08).
- "Corrected PULL 3:" note filed (revision 1), recordedAt 2026-12-07 00:46:14.493832+00: rows now 6,074 (was 6,032), SHA-256 `c72eb3be9038faa94000370c3904dc2f3ca61feb95b42d057964f4b74625b659` (was `dcab067ddcf7bf283f0d6d702b8243ad7a0f7a9c9c2e656cf229b60a23f70c91`); Total Award Amount $144,125,870,146.05 (was $139,901,035,901.75); Total Outlays $20,570,669,991.81 (was $20,517,416,994.18).


# SOURCES — obd_codigos.ipynb

Fetch date for all rows: **2026-12-19**. Quotes are exact (whitespace-normalised) from the fetched page/PDF text. Tier: **P** = primary/official, **S** = secondary (flagged).

## A. Intro claims (what OBD is)

| # | Claim in notebook | Exact quote | URL | HTTP | Tier |
|---|---|---|---|---|---|
| 1 | OBD systems are self-diagnostic systems in vehicle computers | "On-Board Diagnostic (OBD) systems are self-diagnostic systems incorporated into the computers of vehicles." | https://ww2.arb.ca.gov/our-work/programs/obd | 200 | P (CARB) |
| 2 | A detected problem turns on a dashboard warning lamp | "If a problem with an emissions-related component is detected, the OBD system illuminates a warning lamp on the vehicle instrumental panel to alert the driver." | https://ww2.arb.ca.gov/our-work/programs/obd | 200 | P (CARB) |
| 3 | Light usually reads "Check Engine"/"Service Engine Soon", often with engine symbol | "This warning light will typically display the phrase "Check Engine" or "Service Engine Soon," and will often include an engine symbol." | https://ww2.arb.ca.gov/resources/fact-sheets/board-diagnostic-ii-obd-ii-systems-fact-sheet | 200 | P (CARB) |
| 4 | System stores info about the fault for a technician | "The system will also store important information about any detected malfunction so that a repair technician can accurately find and fix the problem." | same as #3 | 200 | P (CARB) |
| 5 | Official guide advises not relying on code lists for repairs without confirming they apply | "The Division recommends that motorists not depend on the DTC codes in this list for vehicle repairs until they confirm the generic DTC codes apply to their vehicles." | https://www.dmv.de.gov/vehicleservices/inspections/pdfs/dtc_list.pdf (Delaware DMV) | 200 | P (state gov) |

## B. Code structure

| # | Claim | Exact quote | URL | HTTP | Tier |
|---|---|---|---|---|---|
| 6 | Code = 5 characters: letter + four hex characters | "are five characters long, with the first letter indicating a category, and the remaining four being a hexadecimal number." | https://en.wikipedia.org/wiki/On-board_diagnostics | 200 | S (Wikipedia) |
| 7 | P = powertrain | "P – Powertrain (engine, transmission and ignition)" | same | 200 | S |
| 8 | C = chassis | "C – Chassis (includes ABS and brake fluid)" | same | 200 | S |
| 9 | B = body | "B – Body (includes air conditioning and airbag)" | same | 200 | S |
| 10 | U = network | "U – Network (wiring bus)" (page footnote: "commonly referred to as the network category, it may originally have been the 'undefined' category") | same | 200 | S |
| 11 | 2nd character is 0–3 | "The second character is a number in the range of 0–3." | same | 200 | S |
| 12 | 0 = generic (SAE), 1 = manufacturer | "0 – Indicates a generic (SAE defined) code" / "1 – Indicates a manufacturer-specific (OEM) code" | same | 200 | S |
| 13 | 2 and 3 depend on letter | "2 – Category dependent: For the 'P' category this indicates a generic (SAE defined) code For other categories indicates a manufacturer-specific (OEM) code 3 – Category dependent: For the 'P' category this is indicates a code that has been 'jointly' defined For other categories this has been reserved for future use" | same | 200 | S |
| 14 | 1st number of the code says SAE-generic vs manufacturer-specific (corroborates 12) | "The first number in the DTC indicates whether the code is an SAE generic code (applies to all OBDII systems) or is specific to the vehicle manufacturer." | https://www.dmv.de.gov/vehicleservices/inspections/pdfs/dtc_list.pdf | 200 | P |
| 15 | Remaining numbers give system/circuit | "The remaining three numbers provide information regarding the specific vehicle system and circuit." | same | 200 | P |
| 16 | 4th and 5th characters = exact problem | "Finally the fourth and fifth characters define the exact problem detected." | https://en.wikipedia.org/wiki/On-board_diagnostics | 200 | S |
| 17 | 3rd character (P0xxx): 0 fuel/air metering + auxiliary emission controls; 7–8 transmission; A–F hybrid | "0 – Fuel and air metering and auxiliary emission controls … 7 – Transmission 8 – Transmission A-F – Hybrid trouble codes" | https://en.wikipedia.org/wiki/On-board_diagnostics | 200 | S |
| 18 | P01xx fuel & air metering | "DTC Codes - P0100-P0199 – Fuel and Air Metering" | Delaware DMV PDF (#5) | 200 | P |
| 19 | P02xx injector circuit | "DTC Codes - P0200-P0299 – Fuel and Air Metering (Injector Circuit)" | same | 200 | P |
| 20 | P03xx ignition/misfire | "DTC Codes - P0300-P0399 – Ignition System or Misfire" | same | 200 | P |
| 21 | P04xx auxiliary emissions | "DTC Codes - P0400-P0499 – Auxiliary Emissions Controls" | same | 200 | P |
| 22 | P05xx speed & idle | "DTC Codes - P0500-P0599 – Vehicle Speed Controls and Idle Control System" | same | 200 | P |
| 23 | P06xx computer/output | "DTC Codes - P0600-P0699 – Computer Output Circuit" | same | 200 | P |
| 24 | P07xx–P08xx transmission | "DTC Codes - P0700-P0899 – Transmission" | same | 200 | P |

Note: Wikipedia's third-character list is not labelled by letter. The notebook applies it **only to P0xxx**, where Delaware DMV (P) corroborates 1–8.

## C. Our site links (curl -L, status only)

| URL | HTTP |
|---|---|
| https://productoguru.com/obd/p0300-falla-de-encendido/ | 200 |
| https://productoguru.com/obd/p0171-mezcla-pobre/ | 200 |
| https://productoguru.com/luces-del-tablero/check-engine/ | 200 |
| https://productoguru.com/obd/ | 200 |

## D. Editorial statements (advice, not factual claims — no source claimed)
- "Un código dice qué sistema detectó la falla, no qué pieza cambiar" and "consulta a un mecánico calificado": owner-requested advice. Only partly backed by #4 and #5; it is worded as advice.

## E. Tried and NOT used
- https://mde.maryland.gov/programs/air/MobileSources/Documents/dtc_decoding.pdf — curl returned **403** (also with browser UA/referer); never fetched, not cited.
- https://www.epa.gov/state-and-local-transportation/vehicle-emissions-obd and the EPA FAQ URL — **404**.
- https://cecas.clemson.edu/cvel/auto/systems/OBD.html — curl failed (no HTTP response); not cited.
- https://www.ecfr.gov (40 CFR 86) — 200 but not read for code structure; no claim taken from it.
- SAE J2012 — not fetched, not reproduced.

## Added after review (2026-12-19)
| Claim | Quote | Source |
|---|---|---|
| Letter meanings | "P - POWERTRAIN, C- CHASSIS, B- BODY, U- NETWORK" | Maryland Department of the Environment, *Decoding DTCs* (2009), archived copy: https://web.archive.org/web/20260108213646/https://mde.maryland.gov/programs/air/MobileSources/Documents/dtc_decoding.pdf |
| P3xxx is split | "P300-P3399 Manufacturer Specific / P3400 - P3499 SAE Generic" | same |
| A = hybrid | "A- Hybrid Propulsion" | same |
| 9 = transmission | "9- Transmission" | same |
| Characters 4–5 | "4th and 5th digits identify the specific fault with the system" | same |

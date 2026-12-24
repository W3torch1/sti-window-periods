# STI Window Periods: an open reference and test-date calculator

A small, open, evidence-based reference for **STI and HIV testing window periods**: how long after a possible exposure each common test becomes reliable. It includes a simple calculator that turns an exposure date into the earliest and conclusive test dates.

**Live page:** https://w3torch1.github.io/sti-window-periods/

## What is in this repository

| File | What it is |
|---|---|
| `index.html` | The reference table and the date calculator (plain HTML, no tracking, works offline) |
| `data/window-periods.json` | The same window periods as machine-readable JSON, for anyone who wants to reuse them |
| `LICENSE` | Content under CC BY 4.0, code under MIT |

## Window periods at a glance

| Infection | Test | Earliest reliable | Conclusive for most people |
|---|---|---|---|
| HIV | RNA (PCR) | ~10 days | not used alone to rule out |
| HIV | 4th generation antigen/antibody (lab) | ~18 days | 45 days |
| HIV | Rapid antibody (finger-prick) | ~23 days | 90 days |
| Chlamydia | NAAT/PCR (urine or swab) | 7 days | 14 days |
| Gonorrhoea | NAAT/PCR (urine or swab) | 7 days | 14 days |
| Trichomoniasis | NAAT/PCR | 7 days | 28 days |
| Mycoplasma genitalium | NAAT/PCR | 14 days | 28 days |
| Syphilis | Antibody (treponemal) | 3 weeks | 12 weeks |
| Hepatitis B | HBsAg | 3 weeks | 12 weeks |
| Hepatitis C | Antibody | 8 weeks | 12 weeks (RNA from ~2 weeks) |
| Herpes (HSV-1/2) | Type-specific IgG | 3 weeks | 16 weeks |

These are typical values from public-health guidance. Individual cases differ: people who have taken PEP or PrEP, or who have symptoms, should follow a doctor's plan.

## Sources

- CDC, *Sexually Transmitted Infections Treatment Guidelines, 2021*: https://www.cdc.gov/std/treatment-guidelines/
- CDC, *HIV testing: types of tests and window periods*: https://www.cdc.gov/hiv/testing/
- WHO, *Sexually transmitted infections fact sheet*: https://www.who.int/news-room/fact-sheets/detail/sexually-transmitted-infections-(stis)
- WHO, *Hepatitis B* and *Hepatitis C* fact sheets: https://www.who.int/news-room/fact-sheets

## Medical review and disclaimer

Medically reviewed by Dr. Kashif Nabi (DHA licence 00230363-003), [STD TEST Clinic Dubai](https://stdtest.clinic/). This is general health information, not medical advice, and it does not replace a consultation with a doctor.

## Contributing

Spotted an outdated value or a better source? Open an issue or a pull request with a link to current CDC, WHO or national guidance.

---

## About STD TEST Clinic Dubai

Made by **STD TEST Clinic Dubai**, a DHA-licensed clinic (facility licence 1144581).
Office 304, Diamond Business Center 2 (DBC2), Umm Suqeim Road, Al Barsha South 3, Dubai, UAE · +971 50 258 6373 · https://stdtest.clinic/

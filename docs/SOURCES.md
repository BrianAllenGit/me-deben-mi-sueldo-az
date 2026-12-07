# Sources, read 2026-11-29 and re-read 2026-12-06

azica.gov (Industrial Commission of Arizona) sits behind a Cloudflare check. Plain curl, a browser-style fetch and a headless Brave run all got the "Just a moment" page (HTTP 403). It was not bypassed. So nothing on this page is stated from azica.gov, and its pages are linked but not quoted. All azleg.gov and dol.gov pages were read with a headless browser or curl and returned 200.

The three open facts in the brief:

| Open fact | Result | Source |
|---|---|---|
| Claim cap ($5,000 vs $12,000) | CONFIRMED $12,000 | A.R.S. 23-356(A), azleg.gov/ars/23/00356.htm: "does not exceed $12,000" |
| Filing deadline (1 year, law firm only) | CONFIRMED one year of accrual | same statute: "filed within one year of the accrual of such claim" |
| ICA phone 602-542-4515 | LEFT OFF | azica.gov unreadable. A web search snippet showed it on old forms and a different number (602-542-4661) in a newer directory, so it is conflicting. The page says to ask the Industrial Commission and links its Labor Department page. |

Other facts:

| Fact on the page | Source | How verified |
|---|---|---|
| "Department" = labor department of the industrial commission of Arizona | https://www.azleg.gov/ars/23/00350.htm | headless browser, text read |
| Wages due within 7 working days or next pay period when discharged; by regular payday when quitting | https://www.azleg.gov/ars/23/00353.htm | text read, quote exact |
| Treble the unpaid wages in a civil action | https://www.azleg.gov/ars/23/00355.htm | text read, quote exact |
| Retaliation prohibited (minimum wage and earned paid sick time article); name confidential "as long as possible" | https://www.azleg.gov/ars/23/00364.htm subsections A to C | text read, quote exact |
| Call 1-866-487-9243 to file; services free and confidential whether documented or not; employer cannot fire or discriminate | https://www.dol.gov/agencies/whd/contact/complaints-spanish and /complaints/information-spanish | curl 200, Spanish text read, number found |
| What to gather (name, company, manager, pay method, pay stubs, hours) | https://www.dol.gov/agencies/whd/contact/complaints/information-spanish | curl 200, list read |
| Phoenix district office 230 N First Ave Suite 402, Phoenix AZ 85003-1725, 602-514-7100 | https://www.dol.gov/agencies/whd/contact/local-offices | curl 200, Arizona section found |
| AZLawHelp 866-637-5341, "Free or reduced fee legal help might be available for those that qualify" | https://www.azlawhelp.org/ | curl 200, number and text found |
| Sister site Know your rights | https://camino.earth/conoce-tus-derechos-az/ | curl 200 |

Dropped on purpose:
- Industrial Commission phone number, mailing address, form field-by-field glossary, "no pague a nadie" warning, "the claim is free": not confirmed on any page I could read.
- Whether AZLawHelp answers in Spanish: not stated on its page, so the page tells readers to ask.
- The overtime-goes-to-federal claim seen in a search snippet: not read on an official page.
- Status and retaliation for ICA claims: nothing read from ICA. Only the statute (minimum wage article) and DOL's own words are quoted.

Our own words, labeled "en palabras simples (nuestras)": the plain-language lines after each quote.

## Re-check 2026-12-06
Every azleg.gov quote, the DOL numbers (1-866-487-9243, 602-514-7100, 230 N First Ave Suite 402), the DOL "gratis y confidenciales" sentence (on the information-spanish page), the gather list and AZLawHelp's number and sentence were fetched again with curl (all HTTP 200) and matched the page text. A.R.S. 23-356 still says $12,000 and one year. azica.gov (page and the 2025 Labor Presentation PDF) still returned 403 to curl and WebFetch.

Unverified, needs a human read of azica.gov:
- Industrial Commission Labor Department phone and mailing address (conflicting numbers in search snippets).
- Name and field-by-field content of the claim form (Labor 3303), so the brief's form glossary is NOT on the page.
- Whether the ICA claim is free, and any "do not pay anyone to file" warning.
- Whether ICA protects people without papers (only DOL's own words are quoted).
- Whether AZLawHelp's line answers in Spanish.

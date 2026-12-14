**[Kentucky Business & UCC Lien Search](https://apify.com/dz_omar/kentucky-business-scraper?fpr=smcx63)** searches the **Kentucky Secretary of State business entity database** and the **Kentucky UCC lien index** and returns each entity as clean, structured data. Search exactly as on the state's own pages: **business name or organization number, city, ZIP code, industry and county, registered agent, current or founding officer**, or a **UCC filing number, debtor organization or individual**. Every entity comes with its **organization number, status, standing, company type, file date, registered agent, principal office, current and initial officers, filed documents with PDF links, activity history, assumed and former names**, plus the **UCC lien filings** recorded against its name (debtors, secured parties, collateral and filing images).

It is built for **lead generation and sales research**, **KYB, credit and lending teams** who check liens before a deal, **process servers and legal work**, and **data teams** who need Kentucky company records in bulk instead of one search at a time on the state website.

## What does Kentucky Business & UCC Lien Search do?

- 🔎 **Every search form of the state, in bulk**: Business Entity Search, Advanced Search (industry, county, number of employees, veteran-owned), Registered Agent Search, Current and Founding Representative Search, and the UCC Lien Search
- 🏛️ **The full entity profile**: status, standing, company type, file date, last annual report, registered agent, principal office, industry, county and every other line of the General Information block
- 👤 **Officers**: current officers and initial officers with their titles
- 📜 **Filing history**: activity history and the filed documents with direct PDF links, assumed names, former names and microfilm records
- 🔒 **UCC liens on each entity**: every UCC filing indexed under the entity's name, with debtors, secured parties, filers, collateral, actions and filing images
- ✅ **Complete rows**: every row says whether its profile and UCC lookup were included, so nothing is silently missing

Running it on Apify also gives you **API access**, **scheduling** (re-check a watchlist of companies or agents every week), **integrations** with Make, Zapier, n8n, Google Sheets and webhooks, and exports to **JSON, CSV and Excel**.

### What data can you extract from Kentucky business records?

| Group | Fields |
|---|---|
| 🆔 Identity | name, organization number, company type, profit or non-profit, state of formation |
| 📊 Status | status, standing, file date, authority date, last annual report |
| 🏢 Place and size | principal office, primary county, industry, number of employees |
| 🏛️ Registered agent | name and address |
| 👤 Officers | current officers and initial officers (title, name) |
| 📜 History | activity history (filing, file date, effective date), filed documents with PDF links, assumed names, former names, microfilm |
| 🔒 UCC liens | file number, filing and lapse date, status, debtors, secured parties, filers, collateral, actions, PDF / TIFF images |
| 🧭 Context | the search that found the entity, the site's own result row, profile link, record status, time of extraction |

### Why use Kentucky Business & UCC Lien Search on Apify?

The state's site shows one profile section at a time and keeps UCC liens on a different website. This Actor takes a whole list of names, agents or officers, opens every profile section for you, looks up the entity's liens in the UCC index, and delivers everything as one dataset you can schedule, export or call over the API.

## How to search Kentucky businesses and UCC liens

1. Click **Try** to open the Actor in Apify Console (or add it to your account).
2. Fill in **one or more search sections**, as on the state's site:
   - **Business Entity Search**: choose **I want to Search By** (business name or organization number, city, ZIP code) and enter **one value per line**.
   - **Advanced Search**: an **Industry Type** and/or **industry description**, a **County**, a **Number of Employees**.
   - **Registered Agent Search**: one agent name per line (the site matches names that contain it).
   - **Current Representative Search**: a **Last Name** (first and middle name narrow it). **Founding Representative Search**: a last name.
   - **UCC Lien Search**: filing numbers like `2026-3435454-88`, debtor organization names, or an individual's surname.
3. Under **Each entity found**, keep **Full record of each entity** and **UCC lien filings of each entity** on (the defaults), or turn them off for the search results only.
4. Set **Maximum results** (0 means no limit) and click **Start**.
5. Download the results from the **Output** tab as JSON, CSV or Excel, or fetch them over the API.

> 💡 You can fill several sections in one run; an entity found by two searches is delivered once. Values the site would not accept (a 4-digit ZIP code, a malformed filing number) are skipped with a notice row (never charged) that says why.

## How much does it cost to search Kentucky businesses?

This Actor uses **pay-per-event** pricing: you pay for results delivered, not for compute time.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Run start (per GB of memory; the default counts as one) | $0.003 | $0.0025 | $0.002 | $0.002 |
| Entity found (name, organization number, status, type from the search) | $0.001 | $0.0009 | $0.0008 | $0.0007 |
| Full record add-on (profile, officers, history, documents; per entity read) | $0.002 | $0.0018 | $0.0016 | $0.0014 |
| UCC lien filing (per filing delivered, in an entity row or as its own row) | $0.002 | $0.0018 | $0.0016 | $0.0014 |

**Example costs on the FREE plan:**

- One entity with the full record and no liens: $0.003 + $0.001 + $0.002 = **$0.006**
- 100 entities with the full record and 20 UCC filings between them: $0.003 + 100 × $0.003 + 20 × $0.002 = **$0.343**
- 1,000 entities, search results only: about **$1.00**

The add-ons are charged only for what a row carries: an entity whose profile could not be read in the run is still delivered and is not charged for it, and an entity with no liens costs nothing extra. Set **Max cost per run** in the run options and the Actor stops cleanly at that budget.

## Input and output examples

### Input

```json
{
    "searchBy": "nameOrNumber",
    "searchFor": ["Tesla"],
    "uccOrganizationNames": ["Smith Farms"],
    "includeDetails": true,
    "includeUccFilings": true,
    "maxResults": 50
}
```

| Input | What it does |
|---|---|
| `"searchFor": ["1053898"]` | The entity with this organization number |
| `"searchBy": "zip"`, `"searchFor": ["40601"]` | Entities whose principal office is in ZIP 40601 |
| `"industryType": "D"`, `"county": "056"` | Manufacturing entities in Jefferson County |
| `"registeredAgentNames": ["CT CORPORATION"]` | Every entity whose registered agent name contains "CT CORPORATION" |
| `"representativeLastName": "Musk"`, `"representativeFirstName": "Elon"` | Entities where this person is a current officer |
| `"uccFilingNumbers": ["2026-3435454-88"]` | That UCC filing, with its parties, collateral and images |

### Output

One record per entity (real output of a Current Representative Search for Musk, Elon; shortened: one officer, two documents and two activities shown, General Information cut to a few lines):

```json
{
    "type": "entity",
    "name": "TESLA, INC.",
    "entityNumber": "1053898",
    "status": "A - Active",
    "standing": "G - Good",
    "entityType": "FCO - Foreign Corporation",
    "initialFilingDate": "4/1/2019",
    "registeredAgent": "CT CORPORATION SYSTEM\n306 W. MAIN STREET\nSUITE 512\nFRANKFORT, KY, 40601",
    "principalAddress": "1 TESLA ROAD\nAUSTIN, TX, 78725",
    "officers": [
        { "title": "President", "name": "Elon Musk" }
    ],
    "generalInformation": {
        "Organization Number": "1053898",
        "Profit or Non-Profit": "P - Profit",
        "Industry": "Miscellaneous Manufacturing Industries",
        "Number of Employees": "Medium (20-99)",
        "Primary County": "Jefferson",
        "State": "TX",
        "Last Annual Report": "4/23/2026"
    },
    "documents": [
        { "filing": "Annual Report", "fileDate": "4/23/2026", "pages": "1 page", "url": "https://web.sos.ky.gov/corpscans/98/1053898-09-99999-20260423-ARP-13003393-PU.pdf" },
        { "filing": "Application for Certificate of Authority", "fileDate": "4/1/2019", "pages": "2 pages", "url": "https://sosbes.sos.ky.gov/BusSearchNProfile/genpdf.aspx?ctr=7462934" }
    ],
    "activityHistory": [
        { "filing": "Annual report", "fileDate": "04/23/2026", "effectiveDate": "04/23/2026" },
        { "filing": "Added assumed name", "fileDate": "07/17/2024", "effectiveDate": "07/17/2024" }
    ],
    "assumedNames": [{ "assumedName": "TESLA", "status": "Active", "expirationDate": "7/17/2029" }],
    "initialOfficers": [],
    "formerNames": [],
    "microfilm": [],
    "uccFilings": [],
    "searchResult": { "name": "Musk , Elon", "title": "President", "organizationName": "TESLA, INC.", "status": "A-Active - Good", "orgId": "1053898" },
    "profileUrl": "https://sosbes.sos.ky.gov/BusSearchNProfile/Profile.aspx/?ctr=1035869",
    "_meta": {
        "source": "current_representative_search",
        "search": { "form": "Current Representative Search", "lastName": "Musk", "firstName": "Elon", "middleName": null, "activeOnly": true },
        "ctr": "1035869",
        "detailStatus": "ok",
        "uccStatus": "ok",
        "moreSearchResults": [{ "name": "Musk , Elon", "title": "Director", "organizationName": "TESLA, INC.", "status": "A-Active - Good", "orgId": "1053898" }],
        "uccSearch": { "organizationName": "TESLA, INC.", "standardResults": 0, "additionalResultsNotAttached": 0, "recordsThrough": "12/10/2026 4:30:00 PM" },
        "scrapedAt": "2026-12-14T20:12:50.262Z"
    }
}
```

A UCC filing (in an entity's `uccFilings`, or as its own `ucc_filing` row for a UCC Lien Search):

```json
{
    "type": "ucc_filing",
    "fileNumber": "2026-3435454-88",
    "filingDate": "9/22/2026 12:48:29 PM",
    "lapseDate": "9/23/2031 12:48:29 PM",
    "status": "A - Active",
    "debtors": [{ "name": "Smith Farms", "dateAdded": "9/22/2026 12:48:29 PM", "address": "2603 Cartersville Road\nPaint Lick KY 40461-9026" }],
    "securedParties": [{ "name": "The Sunrise Group, Inc.", "dateAdded": "9/22/2026 12:48:29 PM", "address": "P. O. Box 237\nElgin IA 52141" }],
    "collateral": [{ "dateFiled": "9/22/2026 12:48:29 PM", "description": "Ten (10) dairy cows together with all substitutions and replacements ..." }],
    "actions": [{ "action": "Initial financing Statement", "fileDate": "9/22/2026 12:48:29 PM", "status": "Active - Filed online" }],
    "documents": [{ "documentType": "UCC Filing - Initial financing Statement", "pdfUrl": "https://web.sos.ky.gov/uccscans/54/2026-3435454-88-2349196-U-20260922-pu.pdf", "fileDate": "9/22/2026 12:48:29 PM", "pages": "1" }]
}
```

Every entity row carries every field (null when not read), so CSV and Excel columns line up; the **Entities and UCC filings**, **Officers and filings** and **UCC liens** tabs of the Output show the columns most people need. `_meta.detailStatus` is `ok` (the full record is included), `partial` (one profile section could not be read; `_meta.unavailableDetails` names it and the add-on is not charged), `not_requested`, `not_found`, `unavailable` (the profile could not be read in this run; the entity is still delivered and the add-on is not charged) or `not_charged` (your budget ran out before the add-on). `_meta.uccStatus` works the same way for the UCC lookup.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[California Business & UCC Lien Search](https://apify.com/dz_omar/california-bizfile-scraper?fpr=smcx63)** | California business entities & UCC liens: status, registered agent and filings |
| **[Delaware Business Search](https://apify.com/dz_omar/delaware-corporations-scraper?fpr=smcx63)** | Registered Agents & Bulk Lookup |
| **[Texas Business Search](https://apify.com/dz_omar/texas-business-scraper?fpr=smcx63)** | Registered Agent, Officers & Locations |
| **[Florida UCC Lien & Business Search](https://apify.com/dz_omar/florida-sunbiz-scraper?fpr=smcx63)** | Florida UCC liens & Sunbiz business records: debtors, secured parties, officers, agent |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Kentucky business records?

The Actor reads information that any visitor can see on the Kentucky Secretary of State's public search pages and UCC index, without logging in. You are responsible for how you use the data, including privacy and marketing rules such as GDPR, CCPA and anti-spam laws. This is not legal advice.

### Do I need a Kentucky account or a login?

No. You only need your Apify account. There are no cookies, API keys or accounts to set up.

### How are the UCC liens of an entity found?

The Actor runs the UCC index's organization search for the entity's exact name and attaches every filing of the standard results. The index's "additional" near-match results are not attached; their number is in `_meta.uccSearch.additionalResultsNotAttached`, and you can read them with a UCC Lien Search for that name.

### Why does a search for an assumed name return a different name?

In Kentucky an assumed name (DBA) has its own entry in the search results, but its profile is the entity that holds it. The row shows that entity's record, and the matched assumed name stays in `searchResult`.

### Are there limits on the searches?

The representative searches of the state's site list at most 300 people per search; when a search reaches that limit the run adds a notice row (never charged), and a first name narrows it. Business name, advanced and registered agent searches are read to the last page.

### How fresh is the data?

Everything is read live from the Secretary of State's pages during the run. The UCC index states the date it covers, delivered as `recordsThrough`.

### Can I use it through the API or on a schedule?

Yes. Start runs from the Apify API, any Apify client, Make, Zapier or n8n, or schedule them in Apify Console, for example a weekly lien check of a list of customers.

### What happens if a run stops part-way?

Every entity is saved as soon as it is read and the run status message says what happened. Entities already delivered are not delivered or charged again.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only**: data visible to any visitor, no login, no cookies.
- **Rate limiting**: modest request rates with back-off.
- **Data protection**: no storage of personal information or unauthorized data collection.
- **Commercial use**: suitable for business intelligence and research.
- No affiliation with or endorsement by the Kentucky Secretary of State is implied.

---

*Kentucky Business & UCC Lien Search by FlowExtract API. Turn any website into structured data.*

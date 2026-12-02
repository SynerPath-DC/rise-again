# Rise Again

A phone-first helper that walks a small business owner through a disaster-recovery loan and grant application: identity checks (KYC), business details, losses and needs. It then checks them against the recovery programmes available in their country.

**Build it for St. Elizabeth. Design it for the whole Caribbean.**

## Design rules
- **Rules as settings, not code.** Each country is one JSON rules pack in `packs/`. The app only reads the pack.
- **Many languages from day one.** The interface runs in English for now; French, Kreyòl and Spanish are built in and switched on per country with `uiLanguages` in the pack. Every applicant is asked which language they prefer, and it is recorded in their file.
- **Phone-first.** A single page of about 81 KB, with no web fonts or images. It works without signal once loaded, and answers stay on the phone.
- **Open data formats.** Applications are exported and imported as `caribbean-msme-application/0.2` JSON.
- **Open source.** MIT licence.

## Run it
Open `index.html` in any browser. There is no build step and no server.

## Where it works
The first question asks where the applicant is located, and lists all 31 Caribbean countries and territories (`region.json`). Jamaica is the prototype, with live programmes. Anywhere else, the applicant can still prepare a full application file, and a banner says that country's programmes are not loaded yet. Once a country has a live pack, its people get full matching automatically.

## Sending the application to a lender
When at least one loan shows **Looks eligible**, the applicant can submit to the lender. The lender replies at once with a reference number, a decision date and an expected payment date, and every later status change shows on the applicant's phone. The hosted demo plays the lender with a fictional **Demo Development Bank (sandbox)**: open `index.html#lender` for its loan department screen. On this public GitHub copy, submission falls back to email. See [docs/lender-integration.md](docs/lender-integration.md) for the full hand-off a real bank would implement.

## Add your country
1. Copy `packs/template.json` and fill in your products, rules, documents, ID formats, regions and lenders.
2. On the last step of the app, open **Rules in use**, paste your pack and press **Load these rules**.
3. To ship it, add your pack to `index.html` as another `<script type="application/json">` block. Set `"status": "live"` and `"country"` to your ISO code from `region.json`.

### Rule format
`{ "f": fact, "op": "eq|gte|lte|true|has", "v": value, "m": messageKey, "sev": "hard|fix" }`
- A failed `hard` rule means **not a match**.
- A failed `fix` rule means **almost there**, and the app shows how to fix it.
- Any unanswered rule means **answer more to check**.

Facts available to rules: every answer, plus `age, trnOk, registered, member, assetDamage, toolsLoss, small, planOk, bankOk, affordOk`.

## Jamaica pack
Checked 2 December 2026. It covers:
- DBJ M5 Business Recovery Programme: Reboot, Rebuild and Refinance tracks.
- MIIC Tools of Trade Grant.
- MIIC FASST-BIZ Grant.
- PSOJ/JMEA/JCC Private Sector MSME Resilience Grant.
- DBJ/JBDC GEMINI.

Loans use standard terms (`standardTerms` in the pack): 8% a year over 6 years, until DBJ publishes terms for each M5 track. Sources are listed inside the pack. Programmes change, so confirm with the lender or the programme before relying on any figure.

## Not financial advice
The app estimates eligibility from published rules. The lender or grant programme makes the final decision.

## Live demo inbox
On the public site, submitted applications go to a demo Supabase inbox. See `docs/supabase-demo.md`. The loan department demo is at `index.html#lender`. Use example data only: the demo inbox is open to anyone with the link.

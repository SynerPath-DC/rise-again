# Lender integration: how an application reaches the loan department

This describes the hand-off between the Rise Again app and a lender's loan department. A development bank or partner lender can implement it to receive qualified applications and send back a reply with dates.

The hosted demo plays both sides with a fictional lender, **Demo Development Bank (sandbox)**. It is not the Development Bank of Jamaica or any real lender. Open the app, go to the last step, and press **Submit application**. To see the bank's side, open `index.html#lender`.

## The flow

```
Applicant's phone                         Lender's loan department
-----------------                         ------------------------
1. Completes KYC + business + needs
2. App checks eligibility (rules pack)
3. At least one loan "Looks eligible"
4. Ticks consent, presses Submit  ──────▶ 5. Receives application (JSON)
                                          6. Automatic reply: reference + dates
7. Sees "Application received",  ◀──────
   reference, decision date,
   expected payment date, and an email
                                          8. Loan officer: KYC checks, review
9. Sees every status change live ◀──────  10. Ask for documents / approve /
                                              schedule payment / mark paid / decline
```

## 1. Submit: `POST /applications`

The body is the open application file the app already exports: `caribbean-msme-application/0.3`.

```json
{
  "schema": "caribbean-msme-application/0.3",
  "created": "2026-12-02",
  "country": "JM",
  "rulesPack": "jm-melissa",
  "currency": "J$",
  "applicant": {
    "location": { "country": "JM", "name": "Jamaica" },
    "preferredLanguage": "en",
    "name": "Joy Campbell",
    "dateOfBirth": "1979-04-12",
    "taxId": { "type": "TRN", "value": "123456789" },
    "id": { "type": "voter", "number": "0123456", "expiry": "2030-06-30" },
    "address": "14 High Street, Black River",
    "region": "St. Elizabeth",
    "phone": "8765550123",
    "politicallyExposed": "no",
    "sourceOfIncome": "business"
  },
  "business": { "name": "Joy's Hard Dough Bakery", "trade": "bakery", "yearsOperating": 11, "workers": 4, "annualSalesBeforeDisaster": 6800000, "registrations": ["muni"], "lender": "JN Bank" },
  "disaster": { "event": "Hurricane Melissa", "affected": "yes", "damage": ["premises","equipment","stock"], "estimatedLoss": 2400000, "evidencePhotos": "yes" },
  "request": { "purposes": ["restart","rebuild"], "amount": 1800000, "monthlyCapacity": 45000, "existingLoans": "no", "preferredYears": 6, "recoveryPlan": "Fix the roof, replace the deck oven, restock…" },
  "matches": [ { "product": "m5reboot", "status": "yes", "gaps": [] } ],
  "documentsReady": []
}
```

The applicant ticks a consent box before submitting. The lender should record the consent time with the application.

## 2. Automatic reply: `201 Created`

The lender replies straight away with a reference number and dates. The applicant sees this on screen, and it is also sent by email or SMS.

```json
{
  "ref": "DDB-JM-20261202-NWKZ",
  "status": "received",
  "receivedAt": "2026-12-02T17:34:00Z",
  "product": { "id": "m5reboot", "name": "DBJ M5 Recovery: Reboot (R2)", "rate": 8, "maxYears": 6 },
  "amountRequested": 1800000,
  "missingDocuments": ["TRN card or letter", "Proof of address (bill from last 3 months)"],
  "eta": { "documentsCheck": "2026-12-07", "decision": "2026-12-14", "disbursement": "2026-12-23" },
  "ack": { "subject": "Application received: DDB-JM-20261202-NWKZ", "body": "Dear Joy, …" }
}
```

### How the dates are worked out
The dates count business days, skipping weekends and the public holidays listed in the country rules pack (`submission.holidays`). The service standards live in `submission.sla`:

| Setting | Demo value | Meaning |
|---|---|---|
| `documentsCheckBusinessDays` | 1 | Identity and documents checked, when every document is ready |
| `missingDocumentsBusinessDays` | 3 | Allowance when documents are still missing |
| `decisionBusinessDays` | 5 | Credit decision after documents are checked |
| `disbursementBusinessDaysAfterApproval` | 7 | Money paid after approval |

These values are demo assumptions. A real lender replaces them with its published service standards. That change is a settings change, not a code change.

## 3. Status updates

Each officer action adds an event and may move the dates. The applicant sees each update live, and a real lender would also send it by SMS or email.

| Status | Set when | Dates |
|---|---|---|
| `received` | Application arrives | All three dates set |
| `in_review` | Officer starts review | Decision date = today + `decisionBusinessDays` |
| `docs_needed` | Officer asks for documents | Decision date moves out by `missingDocumentsBusinessDays` |
| `approved` | Officer approves the amount and term | `decision {on, amount, years, rate, monthly}`; payment date = today + `disbursementBusinessDaysAfterApproval` |
| `scheduled` | Officer sets the payment date | Payment date = chosen date |
| `disbursed` | Money paid | Payment date = today |
| `declined` | Officer declines, with a reason | — |

Event shape: `{ "at": ISO time, "status": "...", "by": "Loan officer, <lender>", "note": "message to the applicant" }`.

## 4. Checks the loan department sees

The officer screen runs these checks on arrival:
- **Tax number:** the TRN matches the country's format.
- **Age:** the applicant is 18 or over.
- **Photo ID:** the government ID has not expired.
- **Politically exposed person:** flagged for enhanced due diligence.
- **Source of income:** shown as given.
- **Location and language:** location and preferred language are shown.
- **Affordability:** the estimated monthly payment is compared with what the applicant says she can repay.

These are only first-pass checks. A real lender still verifies the TRN with Tax Administration Jamaica, checks the ID, runs a credit bureau check, and does its own anti-money-laundering screening.

## 5. What a real deployment needs
- A secure HTTPS endpoint run by the lender. The demo uses a shared store inside the app instead.
- Authentication for the lender's staff, and an audit log of every action.
- Encryption for identity data in transit and at rest, and data handling that complies with Jamaica's Data Protection Act.
- Email and SMS delivery for the acknowledgement and status updates.
- Real service standards and the holiday calendar in the country rules pack.

On a weak signal, if live submission can't connect, the app falls back to email. The applicant copies her application file and sends it to the lender's address from the rules pack.

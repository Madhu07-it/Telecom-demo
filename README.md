# SmartTel - Telecom Self-Care Portal (Prototype)

Single-file frontend demo of the UC-14 Telecom Customer Self-Care & Plan Management Portal.

## Run
Double-click `index.html` (opens in any modern browser). No install needed.
Or serve it: `python3 -m http.server 8000` then open http://localhost:8000

## Demo logins (OTP is always 123456)
| Mobile | Role |
|---|---|
| 9876500001 | Prepaid subscriber |
| 9876500002 | Postpaid account owner + family |
| 9876500003 | Postpaid, bill overdue 35 days (add-ons blocked) |
| 9000000001 | Customer care agent |
| 9000000002 | Product admin |

## Scenarios to try
1. OTP login, and 3 wrong OTPs = 15 min lock
2. Dashboard > "Simulate +1 GB" for 80% / 100% alerts
3. Plans > tick "Simulate provisioning failure" > buy prepaid plan = auto refund
4. Postpaid downgrade (scheduled) and upgrade (pro-rata)
5. Add-ons with 9876500003 = blocked
6. Family tab (9876500002): "+3 GB" until the cap restricts the member
7. Admin: create plan with a future launch date
8. Agent: goodwill credit above 500 needs supervisor approval

## Notes
- Data lives in browser memory only; refresh resets it.
- Backend (Node/Express, MongoDB), PDFKit and Flask AI are not in this prototype. Planned for the full-stack phases.

## Structure
```
smarttel-prototype/
  index.html   (UI, mock data, business rules, AI modules, all in one)
  README.md
```

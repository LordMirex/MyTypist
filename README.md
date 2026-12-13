# MyTypist

A document creator for Nigeria. Pick a template, fill one form, get a clean DOCX or PDF
that prints correctly.

**Free during Beta. No payment required.**

Status: the web app is in beta. This repository is the public face of the product and
holds no application code.

---

## About

A person needs an admission letter, a guarantor form or a transcript request that a
school office will accept. Offices and shops type these by hand, one field at a time, and
still get the spacing wrong.

MyTypist holds the template. The person types each value once and gets the file. A shop
or a cafe does the same for a customer in about two minutes instead of thirty.

---

## What it does

- One form, several documents. Type each value once.
- 13 launch templates, laid out for print on A4.
- Export as PDF, DOCX, or print direct. A shop without Word prints the PDF.
- Send the finished file to WhatsApp, only when the user ticks the box.
- A support code on failure: short code, copy button, support number.

### Templates

Clearance season: admission letter, acceptance letter, guarantor form, affidavit,
undertaking, medical form, clearance form.

Rest of the year: course registration, add and drop, SIWES and IT logbook, hostel
application, change of course, transcript request, letter of introduction, NYSC
mobilisation form.

---

## Who uses it

| Account type | Who |
| :--- | :--- |
| **Personal** | One person making their own documents. |
| **Business** | A shop or a cafe that types documents for customers. |
| **Enterprise** | A school office or a team. |

A cafe keeps its own fee and its own customer list. MyTypist takes no cut.

---

## Signup, three steps

1. **WhatsApp number.** Country code starts at `+234`. Tap `Send code`.
2. **Six digit code.** Typed on the same screen. We send on WhatsApp, and fall back to a
   text message if WhatsApp fails.
3. **Name and password.** Then one short question: where did you hear about us.

Email is not asked at signup. The profile asks for it later, and it is optional.

---

## Status

- The web app runs on a phone and on a PC browser. This is the product in the beta.
- An offline desktop app is planned. It has no date yet.
- Beta accounts cost nothing. No card, no wallet, no tokens, no monthly plan.
- No price per document is shown during the beta.
- There is no Android app and no iOS app.

---

## Screenshots

Not yet. `assets/screenshots/` is reserved for product screenshots and a short tour.
This section gets filled when the beta front end is finished.

---

## Repository layout

```
README.md               this file
CONTRIBUTING.md         how to report a bug or send a change
CODE_OF_CONDUCT.md      how people treat each other here
SECURITY.md             how to report a security problem
CHANGELOG.md            what changed in this public repository
LICENSE                 proprietary notice
docs/                   public notes, including the beta checklist
assets/screenshots/     product screenshots, reserved
.github/                issue forms and the pull request template
```

---

## Repositories

| Repository | Purpose | Visibility |
| :--- | :--- | :--- |
| **MyTypist** (this repository) | Product description, brand, public notes | Public |
| **mytypist-frontend** | The web app | Private |
| **mytypist-backend** | The document engine | Private |

---

## Contributing and security

Read `CONTRIBUTING.md` before you open an issue or a pull request.
Read `SECURITY.md` before you report a security problem. Do not use a public issue for
that.

## License

Proprietary. All rights reserved. See `LICENSE`.

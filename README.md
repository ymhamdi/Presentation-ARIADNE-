# ARIADNE · WaselCare: pitch deck

**HackNHeal 2026 · Track 03: Healthcare Access & Care Coordination**

> One patient. One record. Everyone sees only their part.

**▶ Live interactive deck: https://ymhamdi.github.io/Presentation-ARIADNE-/**

The pitch for [ARIADNE](https://github.com/ymhamdi/ARIADNE), in two versions with the same content:

| Version | What it is | Where |
|---|---|---|
| **Canva deck** | 15 slides on the *Blue White Modern Medical Healthcare* template, with speaker notes | [View in Canva](https://www.canva.com/d/7ASBmme8NaU1SCW) · [`canva/`](canva/) for PDF and PPTX exports |
| **Interactive web deck** | The same 15 slides, animated, with live widgets that replay the app's rules | Live: https://ymhamdi.github.io/Presentation-ARIADNE-/ · or open [`index.html`](index.html) |

![Preview of the 15 Canva slides](preview/canva-deck-preview.png)

## Present the web deck

Open `index.html` in Chrome or Edge, from a clone or a downloaded ZIP. The `assets/` folder must stay next to it.

| Key | Action |
|---|---|
| → · Space · PageDown | Next slide |
| ← · PageUp | Previous slide |
| N | Speaker notes |
| F | Full screen |

You can also click the knots on the thread at the bottom of the screen to jump to a slide.

**What moves and what you can click**

- **Ariadne's thread.** A line along the bottom of the screen draws itself as the pitch goes on. On the cover, threads join Salma's record to the five workspaces, and the diagram follows the mouse.
- **Flowing threads.** Glowing threads drift behind the dark slides, and each slide's content animates in again every time you open it.
- **Core concept.** Click a role (patient, doctor, clinic desk, relative, pharmacist) to light up the 12 data categories that role may see.
- **Fact review.** Confirm or reject each of the 4 facts read from the fictional discharge sheet.
- **Refused by default.** Send a request as Dr. Amira, Dr. Youssef or Sami, and watch the server log and Salma's access history. Switch Sami's access off to see it stop on his next request.
- **Pharmacy.** Dispense 61 (refused), then 20 (40 left), then simulate two pharmacies at the same second.
- **Live demo.** The insulin question is typed out, then refused, with the stand-in model's real answer text.
- **Architecture.** Requests move through the access policy. Refusals go to the audit log.
- **Clinical safety.** A due date passes: "Status unknown", never "Missed".
- **Proof.** Counters run up to 518 tests, 86 refusal tests and 92 API operations.
- **Real screen** buttons open real captures of the running app (synthetic data).

> [!NOTE]
> The interactive widgets **simulate** the app's behaviour for the pitch. They are not connected to the backend. The real behaviour, and the tests that check it, are in the [ARIADNE repository](https://github.com/ymhamdi/ARIADNE).

## Slides

1. Cover
2. The problem: the record exists, but it doesn't travel
3. Core concept: one record, five views
4. How it works: the AI reads, a person decides
5. Consent and access: refused by default, and she can see it
6. Pharmacy: 60 prescribed, never 61
7. Live demo
8. Architecture
9. Medical considerations I: clinical safety
10. Medical considerations II: privacy and Tunisian law
11. Proof: what we measured
12. Business Model Canvas (working hypotheses)
13. Roadmap
14. Team
15. Thank you

Speaker notes for every slide: [speaker-notes.md](speaker-notes.md).

## Sources and honesty

- Every product number (518 tests, 86 refusal tests, 92 API operations, 12 data categories, 51 tables in 11 schemas) comes from `docs/readme-facts.md` in the ARIADNE repository, measured on commit `abb9cf3`.
- 63 % and 53 % vs 27 %: Afrobarometer, Dispatch No. 976, April 2025 (1,200 adults, ±3 points).
- "Fragmented health information systems" and "lack of referral system": WHO EMRO, *Tunisia: Health Systems Profile*, 2013.
- The Business Model Canvas is a set of **working hypotheses**. It has no prices and has not been validated with customers.
- ARIADNE is a prototype, not a medical device. It has not been clinically validated, and all data in it is synthetic. Salma is fictional. Emergency in Tunisia: **190 (SAMU)**.

## Team

| Area | Member |
|---|---|
| Platform, access rules, AI | `Amir-Bannani` |
| Patient record, documents, medication, caregivers (backend) | `dzrder` |
| Patient and caregiver screens | `lou` |
| Doctor, clinic and pharmacy workspaces, care coordination | `ymhamdi` |
| Cancer module | `mednourbenali5-max` |
| Diabetes module | `WalaSelmiii` |
| AI and mobile development | Hamza Achour |

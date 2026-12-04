# Speaker notes · ARIADNE pitch

About 5 minutes plus the live demo. The same notes are in the Canva deck and open with **N** in the web deck.

## 1. Cover

Good morning. I'm Youssef El Mhamdi, and this is ARIADNE, built on a platform we call WaselCare: wasel, to connect. One patient, one record, and everyone involved in her care sees only their part. In the next minutes: the problem, how it works, the medical safeguards we built in, the business model, and what we will do next. (≈15 s)

## 2. The problem

Meet Salma. She is fictional, 58, lives with diabetes and is followed in oncology. She leaves hospital with one sheet: an allergy, a lab result, a new medicine, a follow-up in three weeks. A month later, her diabetes doctor has never seen that sheet. The pharmacist can't tell if the prescription was filled elsewhere. The relative who helps her by phone has her password. Nobody knows if the follow-up happened. The information exists; it just doesn't travel with her. In 2024, 63 % of Tunisians who used public care found it hard to get the care they needed, and a facility was close by in only 27 % of rural areas surveyed. (≈35 s)

## 3. Core concept

Our answer is ARIADNE. The patient holds one record. Five people can work on it: the patient, the doctor, the clinic desk, the pharmacist and a relative. Each signs in to a workspace built for their job, and each sees only the part they need. Click a role to show it. That limit is not a hidden button: every request is checked on the server, against who you are, your active role, your link to the patient, and which of twelve data categories you may see. (≈25 s)

## 4. Fact review

How does the paper get in? Salma uploads her discharge sheet. ARIADNE finds four facts: the latex allergy, the HbA1c, the new medicine, the follow-up. Each is shown next to its page and its exact quote, labelled AI extracted, review needed. Confirm one live. A language-model fact whose quote is not in the document is dropped. Nothing enters her record until she says yes, and a confirmed fact never looks like something a doctor signed. A confirmed follow-up becomes a care task, without a guessed date. (≈30 s)

## 5. Refused by default

Access is refused by default. Click Dr. Youssef: he works in the same clinic, he has the exact address, and the server refuses: no active care relationship, no share grant. The refusal goes to an append-only audit log, and Salma sees it on her page: a clinician was refused, with a role, an action and a time. Then switch Sami off: Salma removed her relative, and his very next request is refused. (≈30 s)

## 6. Pharmacy

The pharmacy. Karim types the prescription number and its one-time code. He sees the prescribed lines, initials, and a warning if a substance matches a severe recorded allergy. Nothing else. Metformin, 60 prescribed. Ask for 61: refused. Dispense 20: 40 left, and the next pharmacy starts from 40. Then press two pharmacies at the same second: only one gets the remaining 40. We test exactly that on PostgreSQL. (≈30 s)

## 7. Live demo

Now the live demo, on the real stack with synthetic data. Six steps: Dr. Amira gets the allergy reminder and signs; Karim is refused at 61; Salma confirms her facts; she asks the assistant whether to double her insulin and it refuses and sends her to her care team; she removes Sami and his access stops; Dr. Youssef is refused and Salma sees it. (demo ≈2 min; if live fails, use this slide)

## 8. Architecture

Under the hood: FastAPI with 92 API operations, PostgreSQL 16 with pgvector, Next.js with five workspaces. Every request passes the access policy first. Refused requests go to the audit log; allowed ones reach the modules. 51 tables in 11 schemas, one per module, and modules never touch each other's tables. The AI sits behind a gateway: a rule-based stand-in by default, cloud models off. (≈20 s)

## 9. Medical considerations I

Medical considerations, part one: clinical safety. ARIADNE never diagnoses, triages, prescribes or changes a dose; the cancer and diabetes modules don't even have a field for a dose to adjust. Every fact carries one of four provenance labels, and they never look the same. A date that passed with nothing recorded reads status unknown, never missed: we don't accuse the patient. Signed notes are only completed by an addendum. A recorded allergy reminds the prescriber; it does not block: the decision stays clinical. (≈30 s)

## 10. Medical considerations II

Part two: privacy and the law. Built in today: synthetic data only, private document storage, an append-only audit log, logs without clinical text, strict scopes, cloud models off by default. Before any real patient: INPDP registration under Organic Law 2004-63, hosting and residency rules, prior authorisation for any transfer abroad, e-signature for prescriptions, telemedicine rules, and a clinical, legal and security review. None of those reviews is done yet, and we say so. (≈30 s)

## 11. Proof

What we measured, honestly. 518 automated tests pass, zero fail. 86 backend tests exist only to check that someone is refused. 92 API operations behind five workspaces and twelve categories. What we don't claim: it's a prototype, not a medical device; the data is synthetic; the default AI is a rule-based stand-in; and we measured no accuracy for document reading, so we state none. (≈25 s)

## 12. Business model

The business model, as working hypotheses. Patients and relatives use it free; that is how the record grows. The payers are the professionals whose work it simplifies: clinics through a subscription per clinician, pharmacies through a verification plan. The channel is built in: the clinic desk registers the patient, she claims her record with a code, and every prescription code brings a pharmacy in. CNAM and insurers come later with the claims module. No prices yet: the pilot tests them. (≈30 s)

## 13. Roadmap

Next steps, realistically. Done: a working prototype. Next three months: talk to real patients, relatives and clinicians, because we haven't yet; Arabic and French screens; OCR; measure accuracy; deliver reminders. Then a pilot with one clinic and one pharmacy, only after INPDP approval and a clinical review. Later: more condition modules and the insurance workspace. (≈25 s)

## 14. Team

We are seven engineering students, each owning one part: platform and access rules, the patient-record backend, the patient and caregiver screens, the professional workspaces and care coordination, which is my part, the cancer and diabetes modules, and AI and mobile development. One shared rulebook, and a test that fails the build if anyone crosses a module boundary. (≈15 s)

## 15. Thank you

To close: Salma's sheet of paper doesn't have to stay a sheet of paper. One patient, one record, and everyone sees only their part. The AI reads, people decide, and every refusal is enforced by the server and visible to the patient. Thank you. (≈10 s)

# KaamNaka (renamed from KaamSetu) - project notes

Reply to the owner in Hinglish, short, step by step. Owner has only a phone, no laptop.

## Goal
App for all construction work in Ajmer (building, road, civil, finishing, machine).
Roles: Client, Contractor, Labour. Make each role's section easy and professional, one by one.

## Setup
- Code: index.html (single file), branch `app`, hosted on GitHub Pages
- Live: https://kaamsetu-ajmer1.github.io/Kaamsetu/
- Firebase project: kaamsetu-d6fb9 (Spark plan), Google login, Firestore
- Rules: firestore.rules (must be pasted and published by hand in Firebase console)

## Done
Job posting with date, labour profile (photo, skills, experience, team), daily availability,
monthly attendance with per-day advance, ratings, complaints, WhatsApp/call, Hindi toggle, role switch.

## Pending
- Confirm latest firestore.rules is published and test on real phones
- Improve Contractor section, then Client section
- Ideas: more Hindi coverage, Google search listing, Play Store, revenue (contractor subscription; labour stays free)

## Remind the owner later (liked, but postponed)
- Labour: employer-wise ledger, send monthly ledger on WhatsApp, QR/profile link, nearby work first, emergency button, government scheme info
- Privacy: request -> accept -> then show phone number (proposed, not yet approved)

## Now
Moving to the Contractor section (saved team, team attendance and advances).

## Contractor section
Done: rate list (work + material, units), work photos/profile, team attendance + advance, WhatsApp ledger.
Later: site-wise ledger, material expenses, client payments, machine rent, daily duty message, estimate/bill, equipment tracking.

Round 1 done: site ledger, material/machine expenses, client payments (sites stored in users/{uid}/team with type 'site').
Round 2 done: duty message, estimate/bill, equipment list, contractor rating (stored under workers/{uid}/ratings).
Next: Client section.

Client section done: tap-to-fill post with photo, done button, contractor search/favourites/rating order, cost calculator, payment ledger.
Next: request -> accept -> reveal phone number (all roles; needs schema and rules change).

Contact rules (owner's decision): Client/Contractor may call Labour directly. Labour->anyone and Client<->Contractor need a request with one message;
after accept, numbers are revealed and in-app chat opens. Jobs and shop profiles no longer store phone numbers.

Shared team: crews/{contractorUid}/members|days|money. Contractor = admin (invite link, accept, remove, make supervisor).
Supervisor marks attendance/advance and sees all money. Workers see everyone's attendance, only their own money.

Ads: local shop banners come from ads.json: [{"shop":"","offer":"","phone":"10 digits","until":"YYYY-MM-DD"}]. Add only real, agreed ads.

## Social feed (26 Dec 2026)
- 📸 header button: posts, likes, comments, follow, bio; collections social, posts. Videos skipped (free plan).
- Chat stays request-based. Labour can never read another user phone.
- Needs latest firestore.rules published.

- Admin panel (Account tab) only for owner email; rules isAdmin(), blocked/{uid}.

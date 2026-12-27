---
title: "Assignment 3 — Data Modeling: Event Ticketing"
author: "Daniyar Nataliyev and Nauryzbay Kinayatov (SE-2536)"
date: "Academic Year 2026–2027"
geometry: margin=18mm
fontsize: 9pt
colorlinks: false
header-includes:
  - \usepackage{float}
  - \usepackage{graphicx}
  - \setlength{\parskip}{3pt}
  - \setlength{\parindent}{0pt}
---

\newpage

# 1. Evaluate the workload

**Scenario (topic 12: Event ticketing).** Students and other visitors find events, choose a ticket tier and reserve one to eight tickets for one event in an order. Organizers publish events and maintain venues. Staff scan tickets at entry. The main business rule is that an event must not sell more tickets than a tier allows; this design does not process external payments.

**Size assumptions.** These are planning estimates, not measurements. About 10 new events and 55 new orders are added per week in the first months; a successful launch may grow to about 20 new events and 1,250 new orders per week. One order has about 1.6 tickets. About 2–5 tiers are offered per event. Peak traffic is much higher than the daily average.

| Entity | Today | After one year | Approx. size each | Reason |
|:--|--:|--:|--:|:--|
| Venue | 30 | 80 | 0.4 KB | Campus and partner halls grow slowly. |
| Event | 200 | 1,200 | 2 KB | About 20 new events weekly at the later rate. |
| Ticket tier | 600 | 3,600 | 0.15 KB | Average 3 tiers per event; embedded. |
| Attendee | 20,000 | 90,000 | 0.5 KB | About 1,350 new accounts weekly later. |
| Order | 5,000 | 70,000 | 0.7 KB | About 1,250 new orders weekly later. |
| Ticket | 8,000 | 112,000 | 0.35 KB | Average 1.6 tickets per order. |

| Rank / operation | Type | Estimated frequency | Main requirement |
|:--|:--|:--|:--|
| O1. List upcoming events with city and remaining places | Read | 20/s peak | Fast, available; counters reasonably fresh |
| O2. Open event, venue summary and ticket tiers | Read | 8/s peak | Fast, current tier availability |
| O3. Reserve 1–8 tickets for one event | Write | 2/s peak | Durable; never oversell |
| O4. Show an attendee's orders and tickets | Read | 3/s peak | Fast, fresh after purchase |
| O5. Check in one ticket by QR code | Write | 1/s at entrance peak | One use only, immediate result |
| O6. Create an attendee account | Write | 100/day | Durable, unique email |
| O7. Publish or change event details | Write | 10/day | Durable; show current details |
| O8. Change venue address | Write | 2/day | Correct venue data; refresh copies |
| O9. Count sales for an event | Read | 20/day | Within a few seconds |

# 2. Map entities and relationships

**Conceptual entities.** Venue: ID, name, city, address, capacity. Event: ID, title, category, time, status. TicketTier: ID within event, name, price, capacity. Attendee: ID, name, email. Order: ID, time, status, total. Ticket: ID, QR code, state. The ERD shows the business concepts before making MongoDB storage decisions. An attendee can attend many events, and an event can have many attendees through orders and tickets: this is the many-to-many relationship.

![Conceptual ERD](erd.png){width=100%}

**Venue–Event (1 to 5–40 events per venue each year).** Event pages often need the venue name and city (O1–O2). Venues are also searched separately, shared by many events, and a venue's address can change independently (O8). **Reference** `venueId`; also copy only name and city into a small event snapshot for listing (Extended Reference). The authoritative address remains in `venues`.

**Event–TicketTier (1 to 2–5 tiers).** All tiers are shown with the event (O2), and a tier has no useful independent life outside that event. Tier price or remaining quantity changes, but the list is small and bounded. **Embed** `tiers[]` in `events` so the event detail is one read and the tier counter is updated in its event document.

**Attendee–Order (1 to 0–10 orders per attendee yearly).** O4 asks for one attendee's orders, but the order history grows without a fixed limit. Orders must be searched by date and change independently (reservation state). **Reference** `attendeeId` in `orders` and index it; do not keep an ever-growing order array on the attendee.

**Event–Order (1 to 0–500 orders per event).** An organizer may report sales by event (O9), but browsing an event does not need every order. Orders change separately and are searched by attendee and event. **Reference** `eventId` in `orders`; an order belongs to exactly one event so its small `items[]` can stay bounded.

**Order–Ticket (1 to 1–8).** O4 reads tickets with an order, but O5 searches and updates one ticket by QR code independently. Large event ticket lists also grow over time. **Reference** `orderId` in `tickets`, even though a small ticket array could have been embedded in an order.

**Event–Ticket (1 to 0–2,000) and Attendee–Ticket (1 to 0–20/year).** Ticket validation uses event and ticket IDs; tickets can be listed for a holder. Neither full list is needed on event or attendee pages, and both lists grow. **Reference** `eventId` and `attendeeId` in each `tickets` document. The purchaser is the holder in this first version; ticket transfer is outside scope.

![Collection relationship diagram](crd.png){width=95%}

# 3. Finalize the collections

All `_id` values are application-generated, unique **BSON String** IDs, which makes the sample JSON directly usable. `Date` and `Decimal128` appear in valid Extended JSON below. R = required. Every nested field is required unless stated otherwise. Monetary values are nonnegative Decimal128 in KZT. Dates are UTC. The complete JSON examples are also in `data/samples/`.

**venues** — `_id` String R (`V` plus digits); `name` String R (1–120 chars); `city` String R (1–80); `address` String R (1–200); `capacity` Int32 R (1–20,000). Operations O2, O7, O8. Index: `_id` built in; `{city:1, name:1}` for venue selection by city. No arrays; one venue remains small. Changing a venue does not silently alter historical event snapshots.

```json
{"_id":"V001","name":"AITU Main Hall","city":"Astana","address":"Mangilik El Avenue 55/11","capacity":800}
```

**events** — `_id` String R (`EV` plus digits); `title` String R (1–150); `category` String R (conference/workshop/concert/sport); `startsAt` Date R; `status` String R (draft/published/cancelled); `venueId` String R, valid venue ID; `venueSnapshot` Document R with `name` String and `city` String (same lengths as venue); `tiers` Array R of **2–5** Documents: `tierId` String unique within event, `name` String 1–60, `price` Decimal128 >=0, `capacity` Int32 1–2,000, `remaining` Int32 0..capacity; `ticketsSold` Int32 R >=0. Invariant: `ticketsSold = sum(tier.capacity - tier.remaining)` for confirmed reservations. Operations O1–O3, O7, O9. Indexes: `{status:1,"venueSnapshot.city":1,startsAt:1}` for O1 city browsing, and `_id` for detail/purchase; consider `{status:1,startsAt:1}` if browsing without city becomes frequent. Tiers are capped at five; no orders/tickets stored inside event. Max document stays far below 16 MiB.

```json
{"_id":"EV101","title":"AITU Technology Forum","category":"conference","startsAt":{"$date":"2027-02-20T10:00:00Z"},"status":"published","venueId":"V001","venueSnapshot":{"name":"AITU Main Hall","city":"Astana"},"tiers":[{"tierId":"STANDARD","name":"Standard","price":{"$numberDecimal":"2500.00"},"capacity":300,"remaining":298},{"tierId":"STUDENT","name":"Student","price":{"$numberDecimal":"1500.00"},"capacity":100,"remaining":100}],"ticketsSold":2}
```

**attendees** — `_id` String R (`A` plus digits); `name` String R (1–120); `email` String R (lowercase email, max 254); `createdAt` Date R. Operations O4, O6. Indexes: `_id`; `{email:1}` unique for login. No orders or tickets arrays: they grow without a limit, so they live in separate collections.

```json
{"_id":"A001","name":"Aruzhan Sarsenbayeva","email":"aruzhan.sarsenbayeva@example.com","createdAt":{"$date":"2027-01-10T08:30:00Z"}}
```

**orders** — `_id` String R (`O` plus digits); `attendeeId` String R, valid attendee ID; `eventId` String R, valid event ID; `createdAt` Date R; `status` String R (confirmed/cancelled); `items` Array R of **1–8** Documents: `tierId` String, `qty` Int32 1–8, `unitPrice` Decimal128 >=0; total item quantities <=8 and tier IDs must exist in the event; `total` Decimal128 R >=0, sum(qty * unitPrice). Operations O3, O4, O9. Indexes `{attendeeId:1,createdAt:-1}` and `{eventId:1,createdAt:-1}`. Item array is capped at 8 units and no ticket history is embedded; order size stays small.

```json
{"_id":"O001","attendeeId":"A001","eventId":"EV101","createdAt":{"$date":"2027-02-01T12:00:00Z"},"status":"confirmed","items":[{"tierId":"STANDARD","qty":2,"unitPrice":{"$numberDecimal":"2500.00"}}],"total":{"$numberDecimal":"5000.00"}}
```

**tickets** — `_id` String R (`T` plus digits); `eventId` String R; `orderId` String R; `attendeeId` String R; `tierId` String R; `qrCode` String R (unique, 1–100 chars); `status` String R (valid/used/cancelled). All references must point to corresponding existing documents and the order must have the same event and attendee. Operations O3–O5. Indexes `{qrCode:1}` unique, `{orderId:1}`, `{attendeeId:1,eventId:1}`. One ticket per document; events can sell thousands of tickets without growing a parent array.

```json
{"_id":"T001","eventId":"EV101","orderId":"O001","attendeeId":"A001","tierId":"STANDARD","qrCode":"AITU-2027-EV101-T001","status":"valid"}
```

# 4. Apply two design patterns

**Extended Reference for O1–O2.** Before: event `{"_id":"EV101","venueId":"V001"}` and the UI must read `venues` to show the city. After: `{"_id":"EV101","venueId":"V001","venueSnapshot":{"name":"AITU Main Hall","city":"Astana"}}`. A list of events can now show the venue summary with one collection read. Cost: name/city are duplicated in many events. On venue edit (O8), update future published events' snapshots; a background repair job may be needed if that update fails. Keep the full address authoritative in `venues` and display it only after an extra read.

**Computed for O1 and O9.** Before: `{"_id":"EV101","tiers":[{"tierId":"STANDARD","capacity":300},{"tierId":"STUDENT","capacity":100}]}`; the listing would have to count tickets each time to show availability. After: `{"_id":"EV101","tiers":[{"tierId":"STANDARD","capacity":300,"remaining":298},{"tierId":"STUDENT","capacity":100,"remaining":100}],"ticketsSold":2}`. The event list reads small counters instead of scanning tickets. Cost: counters duplicate facts from `tickets` and must be updated with reservation changes. In this design, a guarded update changes `remaining` and `ticketsSold` **in the same event document**, and a transaction groups that update with order/ticket inserts. A periodic count of confirmed tickets can detect drift.

# 5. Evaluate the model

The following commands use the **sample field names and values**. The third command is the stock update inside a purchase transaction; it is deliberately conditional, so a full tier cannot be oversold. Order and ticket inserts must commit in the **same MongoDB transaction** as that update. If `matchedCount` is 0, abort and report sold out. The sample event starts with 298 STANDARD places, so a successful reservation of two changes it to 296 and `ticketsSold` from 2 to 4.

**O1 — browse upcoming published Astana events.** In a real app `now` is the current time; this fixed date makes the example match the sample.

```javascript
db.events.find(
  { status: "published", startsAt: { $gte: ISODate("2027-02-01T00:00:00Z") },
    "venueSnapshot.city": "Astana" },
  { title: 1, startsAt: 1, venueSnapshot: 1, ticketsSold: 1,
    "tiers.name": 1, "tiers.remaining": 1 }
).sort({ startsAt: 1 }).limit(20)
```

**O2 — open event with its tier availability and venue summary.**

```javascript
db.events.findOne(
  { _id: "EV101", status: "published" },
  { title: 1, startsAt: 1, venueSnapshot: 1, tiers: 1 }
)
```

**O3 — reserve two STANDARD places.** This is the conditional update within a transaction, not a complete purchase implementation. The application must also validate order IDs and quantity, insert a confirmed order and two tickets with unique IDs, and commit with majority write concern. On any failure it aborts the transaction.

```javascript
db.events.updateOne(
  { _id: "EV101", status: "published",
    tiers: { $elemMatch: { tierId: "STANDARD", remaining: { $gte: 2 } } } },
  { $inc: { "tiers.$.remaining": -2, ticketsSold: 2 } }
)
```

**Critical evaluation.** A relational model would have separate tables for all six ERD entities and foreign keys for each relationship. An event page would join Event, Venue and TicketTier, while sales and personal ticket pages would join further tables. In this MongoDB model, TicketTier becomes an embedded, bounded array; Venue remains independent but its name/city are copied; Attendee, Order and Ticket remain independent collections with references. O1 and O2 read a single event document, and availability changes atomically inside it. In return, the venue snapshot and sales counters require careful updates, and orders/tickets across collections need a transaction for O3. MongoDB does not enforce these reference constraints automatically; the application validates them. This is **“a bit of both”**: embed small data read together and reference large or shared data. It fits a modest catalog with growing orders and tickets better than embedding the entire purchase history.

**AI usage.** ChatGPT helped draft the workload assumptions, model, diagrams, sample documents, queries and wording. The team must review and correct these assumptions against its chosen LMS topic, test the queries during implementation, and be able to explain each design choice individually. [Add each student's actual review/change before submission.]

**Team repository:** https://github.com/Natalyev/nosqlasik3 .

**References:** Assignment 3 brief; MongoDB documentation, *Documents* (16 MiB size limit), *Atomicity and Transactions* and *Transactions*: https://www.mongodb.com/docs/manual/core/document/ ; https://www.mongodb.com/docs/manual/core/write-operations-atomicity/ ; https://www.mongodb.com/docs/manual/core/transactions/ .

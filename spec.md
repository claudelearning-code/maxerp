# MAX ERP — Stores (Inventory) spec

## The business

Dynamic Engineers Pvt. Ltd. makes 18" fans and motors for OEM brands (Crompton, Gold Medal, Singer,
Luker, KWW and others): 117 fan models built from about 581 components — stator cores, copper wire,
guards, pipes, packing boxes and consumables. Two store keepers receive material at the gate and
issue parts to the assembly line. The production supervisor decides each day's build, and purchase
reorders parts. Today every store entry is typed into the IMS V.02 Excel sheet, usually late.

The problem is a stock figure nobody can trust. Entries are missed or typed hours later, and stock
used to be deducted only when finished fans were dispatched (**backflush**), not when parts
physically left the store. So the sheet shows parts that are already on the line, a shortage is
found only when a part runs out, and the line stops. This app fits as the **Stores module of
MAX ERP**. It is inventory and nothing else: it records every physical movement of a part, at the
moment it happens, by the person who moved it. Ordering, money and finished fans stay in the other
ERP modules.

## The core flow

```
 Supplier truck            Evening before                Morning                 End of day
 ─────────────             ──────────────                ───────                 ──────────
 RECEIPT (GRN)      ┌──▶   DAILY PLAN            ──▶    KIT ISSUE        ──▶    LINE RETURN
 store keeper       │      supervisor enters             store keeper            store keeper
 counts & records   │      "model X × 500"               issues the kit          returned qty ↑
 stock ↑            │      app checks the kit            stock ↓                 scrapped qty (reason)
       │            │      against stock →
       ▼            │      SHORTAGES shown now,
 STOCK (per part) ──┘      not when the line stops
       │
       ├──▶ REORDER LIST ──▶ purchase raises the PO in MAX ERP Buying (hand-off)
       ├──▶ SUPPLIER RETURN (rejected by QC) stock ↓
       └──▶ STOCK COUNT (physical check) → difference posted as a correction
```

> Every movement of a part into, out of and back into the store, recorded on a phone at the
> moment it happens, so the stock figure matches the shelf and tomorrow's shortages show up
> tonight. It doesn't raise purchase orders, it doesn't inspect material, it doesn't value stock
> in rupees, and it doesn't track finished fans.

## Data model

```
 Part ◀── BOM line ──▶ Fan model
  ▲
  │  every record below writes Stock Movements against Parts
  │
 Stock Movement ◀── Receipt (from Supplier)
                ◀── Kit Issue (against a Daily Plan)
                ◀── Line Return (against a Daily Plan)
                ◀── Supplier Return (against a Receipt)
                ◀── Stock Count
```

| Record | Fields that matter |
|---|---|
| **Part** | code (e.g. ST18001A), name, unit (Pcs / Kg / Mtr …), max level, **current stock** (worked out from movements, never typed) |
| **Fan model** | code (e.g. CRO18-PFCB), name, brand, active yes/no |
| **BOM line** | fan model, part, quantity per fan (decimals allowed — 0.127 kg of wire) |
| **Supplier** | name, GSTIN. One supplier list, shared with MAX ERP Buying |
| **Daily Plan** | date, lines of (fan model, quantity to build), who made it. Status: `draft → released → issued → closed` |
| **Receipt** | date and time, supplier, challan / bill no., lines of (part, quantity counted), store keeper |
| **Kit Issue** | daily plan, lines of (part, quantity required, quantity issued, **reason if issued < required**), store keeper |
| **Line Return** | daily plan, lines of (part, returned qty, scrapped qty, scrap reason) |
| **Supplier Return** | receipt it came in on, lines of (part, quantity), reason |
| **Stock Count** | date, lines of (part, stock in app, counted qty, difference). Status: `counting → posted` |
| **Stock Movement** | part, quantity (+ in / − out), type, the record that caused it, who, when |

Daily Plan states: `draft` (supervisor still editing) → `released` (locked; the store can see it
and prepare) → `issued` (kit issued) → `closed` (line returns recorded). A released plan can go
back to `draft` only until the kit is issued.

Choices that are easy to get wrong:

- **Stock is never typed in.** A part's stock is the sum of its movements, starting from one
  opening count. Corrections happen only through a Stock Count, which records the difference with
  who and why. This is what stops the drift: every number has a history.
- **Stock goes down at issue, not at dispatch.** Backflush is removed. Once a kit is issued, those
  parts are on the line and no longer in the store.
- **Records are never edited after saving.** A wrong receipt or issue is fixed with a reversing
  entry, so the history always shows what happened. A Kit Issue copies the required quantities
  from the BOM at the time of issue, so later BOM changes don't rewrite old issues.

## Screens

#### Today — the heart of the app
Opens on a phone for the store keeper. Shows today's released plan, the kit for it (each part:
required, in stock, short) and one **Issue kit** button. It also has quick buttons for **Receive
material** and **Line return**. Shortages are in red at the top. It does not show money, orders
or reports.

#### Tomorrow's plan
For the production supervisor. Add fan models and quantities. As each line is added the app shows
the kit and every part that would be short, with how many fans can be built with the current
stock. **Release** locks the plan for the store. It doesn't schedule people or machines.

#### Receive material
Choose the supplier, enter the challan no., then add parts by code or name with the counted
quantity. Saving puts the stock up immediately. A list of today's receipts sits underneath.

#### Issue kit
Opened from Today. Quantities come filled in from the plan × BOM. The store keeper can only lower a
quantity, and must give a reason (e.g. "only 300 in stock"). Saving takes the stock down.

#### Line return
For a plan that has been issued: per part, the returned quantity and the scrapped quantity with a
reason (picked from a short list the admin keeps). Saving closes the plan.

#### Stock
Every part with its stock, max level and zone (red under 33 % of max, yellow under 66 %, green
above; anything at or below zero flagged). Search and filter by zone. Tap a part to see its
**movement history**: every receipt, issue, return, scrap and correction, who did it and when.

#### Reorder list
Parts in the red zone, plus parts short for released plans, with the quantity needed to get back
to max. Purchase reads this and raises the purchase order in MAX ERP Buying. There is no order
button here.

#### Supplier return
Pick a receipt, then the parts and quantities going back, with a reason. Stock goes down.

#### Stock count
Start a count (all parts or one category), enter counted quantities on the phone, review the
differences, then **Post**. Only the Stores Head or Admin can post.

#### Empty view
Before the opening stock is loaded, every screen shows one message: "Load opening stock first",
with a link for the Admin to import it from the IMS sheet. No other view works on an empty store.

#### Settings
The signed-in user's own account, reachable from the user menu in the app shell. Available to
every role.

- **Profile** — name, and anything the app displays about them. Editable.
- **Credentials** — change email address and change password. Both go through the app's sign-in
  service rather than being stored by the app. Changing an email requires confirming the new
  address, and changing a password requires the current one.
- Team management is **not** here — that's an admin screen. Settings is strictly "my own account".

#### Admin
For the Admin only. **Team**: invite, assign a role, deactivate. **Parts and BOMs**: import from the
Master BOM sheet, edit max levels. **Opening stock**: one-time import from the IMS sheet. **Scrap
reasons**: the short list used on Line return.

There is no public or logged-out view. Signed-out people see only the sign-in page.

## Roles

| | Store Keeper | Production Supervisor | Purchase | Stores Head / Admin |
|---|---|---|---|---|
| Receive material | ✅ | ❌ | view | ✅ |
| Issue kit, line return | ✅ | view | ❌ | ✅ |
| Supplier return | ✅ | ❌ | view | ✅ |
| Make and release a daily plan | view | ✅ | view | ✅ |
| Stock, movement history | view | view | view | view |
| Reorder list | view | view | view | view |
| Enter a stock count | ✅ | ❌ | ❌ | ✅ |
| Post a stock count (correction) | ❌ | ❌ | ❌ | ✅ |
| Reverse a saved entry | ❌ | ❌ | ❌ | ✅ |
| Admin: team, parts, BOMs, max levels | ❌ | ❌ | ❌ | ✅ |

## Tech stack

This app is the Stores module **inside MAX ERP**, not a separate app. It uses MAX ERP's screens,
menu, part list, BOMs and supplier list, and replaces the stock screens that Kitting 360 has today.

- **MAX ERP (plain HTML and JavaScript)** — the existing system the screens are built into,
  so Stores, Buying and Kitting all read the same parts and the same stock.
- **A shared online database** — where the records live. Today MAX ERP keeps data inside each
  person's browser, so the two store keepers' phones would each see a different stock. That must
  change before this module goes live. The default is **Convex**, a hosted database that pushes
  changes to every open screen at once, so stock moves on every phone the moment an entry is
  saved.
- **WorkOS** — sign-in: login, invites and password resets, handled by a service built for it, so
  the app never stores passwords itself.

## Later

- Raising purchase orders from the reorder list — stays in MAX ERP Buying.
- Finished fan stock and dispatch — elsewhere in MAX ERP (Selling / Sampark).
- Holding received material for quality inspection — LabQC.
- Stock value in rupees — Accounts.

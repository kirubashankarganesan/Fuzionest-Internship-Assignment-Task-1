# Task 1: Dealer Payment Follow-ups: Problem and Design

A one-page problem note and a main-screen design for a building-materials manufacturer whose ~300 dealers in Tamil Nadu pay late, and whose collections are tracked in Excel.

![Sales rep screen design](sales-rep-screen.png)

## The brief

> **The situation:** A building-materials manufacturer sells through about 300 dealers across Tamil Nadu. Dealers buy on credit and pay within 30 to 60 days. The accounts team tracks payments in Excel and sales reps follow up by phone. Payments are often late, reps forget follow-ups, and the sales head does not know who owes how much until the month ends.
>
> 1. Write a one-page note: who the users are, their top 3 pain points, the goal, and how you would measure success.
> 2. Design the main screen for the sales rep or the sales head (Figma, a simple HTML page, or a clear hand sketch).
> 3. Name one feature you would NOT build in the first version, and explain why.

## Deliverables

| File | What it is | Brief item |
|---|---|---|
| [one-page-note.pdf](one-page-note.pdf) | The one-page note (A4) | 1 and 3 |
| [one-page-note.html](one-page-note.html) | Source of the note | 1 and 3 |
| [sales-rep-screen.html](sales-rep-screen.html) | Interactive main-screen design for the **sales rep** (open in any browser) | 2 |
| [sales-rep-screen.png](sales-rep-screen.png) | Image of the screen with design notes | 2 |

## Interactive screen

To open the screen: double-click `sales-rep-screen.html`. Use **‹ ›** (or swipe on a phone) to move between dealers. Click **"✔ Log outcome"** on a card to open a small form inside it.

What each button does (demo only; nothing is saved to a server):

| Button | What happens |
|---|---|
| **‹ ›** | Moves to the previous or next dealer and updates "1 of 5" and the dots |
| **📞 Call** | Shows "Calling …". On a real phone this would open the dialler |
| **📅 Promise date** | Opens the log form with "Promised to pay on" already chosen |
| **✔ Log outcome → Save** | Marks the card "✔ Logged today: …", updates "Calls today 1 / 5" and "4 left", and moves to the next dealer |
| **↺ Reset demo** | Clears everything and goes back to card 1. The page also resets itself every time it is opened or refreshed |

How it is built: the log form uses the plain HTML `<details>` tag. The carousel uses CSS `scroll-snap`, so a swipe stops exactly on a card. A small script at the bottom of the file handles the buttons and keeps the counters up to date.

---

## Approach

### Step 1: Understand the real problem

The company **has** the information (the Excel sheet), but:

- it **does not reach the right person at the right time**: the sales head sees it only at month end;
- **nobody is reminded to act on it**: reps rely on memory;
- **what dealers promise is lost**: "I'll pay on the 15th" is not written anywhere.

A small story: Murugan Traders takes ₹1 lakh of cement on 1 Dec, due 31 Dec. The rep forgets to call. 31 Dec passes. The sales head finds out only on 31 Jan, a month late, when the money is harder to recover.

### Step 2: Users

| User | Role | What they need |
|---|---|---|
| **Sales rep** (primary) | Calls and visits dealers | "Whom do I call today, and what did they say last time?" |
| **Sales head** (primary) | Responsible for collections | Who owes how much, on any day, not just at month end |
| **Accounts team** (secondary) | Maintains invoices and payments | Payments they enter are visible to sales immediately |
| Dealers (not users in v1) | Pay the money | Timely, consistent reminders |

### Step 3: Top 3 pain points

1. **The sales head cannot see the position until month end**, so problems are found weeks late.
2. **Follow-ups depend on the rep's memory**, so calls are missed, and calls *before* the due date almost never happen.
3. **Promises and call history are not recorded**, so every call starts from zero and repeat promise-breakers are not spotted.

### Step 4: Goal

> Get dealers to pay on time by giving every due or overdue payment an **owner and a next action**, and by letting the sales head see who owes what **every day instead of once a month**.

### Step 5: How to measure success

- % of outstanding amount that is overdue goes **down**
- Amount overdue for more than 60 days goes **down**
- Follow-up completion rate goes **up** (≥ 90% of planned calls logged)
- Promise-kept rate is **tracked**, then rises
- The time for the head to know the position falls from **month end to the same day**
- Daily active reps reach ≥ 80%. **Adoption comes first**: if reps don't use it, nothing else improves.

### Step 6: Screen design (why the sales rep?)

The **rep is the person who acts**. If reps call the right dealers at the right time, the sales head's numbers improve as a result. Every outcome a rep logs also gives the head the live data they are missing.

The screen answers one question: **"Whom should I call today, and what happened last time?"**

| Part of screen | Why |
|---|---|
| 4 summary tiles | The rep sees their position in 2 seconds |
| Call list, most urgent first | No need to remember. The order is 30+ days overdue or broken promise → promised today → overdue → due soon |
| One dealer at a time (carousel) with **‹ 1 of 5 ›**, dots and "5 left" | A long list is tiring to scroll on a phone. The rep focuses on one dealer, swipes or taps for the next, and always knows how many calls remain |
| Last call outcome on each card | Each call continues the last one; broken promises stand out |
| Promise date button | A dealer's promise is saved, and the dealer comes back on the list on that date |
| Log outcome in a few taps | If logging is slow, reps skip it and the data becomes useless |
| Yellow "due soon" cards | A friendly call *before* the due date prevents late payment |
| Colour + text label | Colour shows urgency quickly; the text label is there for colour-blind users |
| Mobile size | Reps are on the road, not at a desk |

### Step 7: The feature I would NOT build in version 1

**Live integration with Tally / the ERP system.**

- It is the most expensive and slowest part to build.
- It needs access to accounting systems.
- It does **not** solve the core pain (forgotten follow-ups, no visibility).
- A **daily Excel upload** by accounts, who already keep that Excel, gives a same-day view.
- First prove that reps use the list every day. Then integration is worth building.

> All dealer names and amounts in the screen are sample data for illustration.

# Campus Event Management System

A web app where students find and join campus events, organizers manage them, and admins approve them.

### [▶ Open the live app](https://nabonita-das.github.io/Campus-Events/) · [📄 Read the IEEE-style report](report/Campus_Event_Management_IEEE_Report.pdf)

![Home page](images/home.png)

| | |
|---|---|
| **Updated by** | Nabonita Das |
| **Original project** | Software Engineering group project, University of Michigan-Dearborn, Fall 2025 |
| **Latest update** | December 2026 |
| **Built with** | React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Vitest |

## Try it

No sign-up is needed. Open the [live app](https://nabonita-das.github.io/Campus-Events/) and click one of the yellow buttons:

| Button | What you can do |
|---|---|
| **Try as Student** | Search events, register, join a waitlist, get a QR code, add an event to your calendar |
| **Try as Organizer** | Create and edit events, save drafts, see the seats chart, check in students, download the attendee list |
| **Try as Admin** | Approve or reject new events, see published and deleted events |

Your changes are saved only in your own browser. Click **Reset demo data** on the home page to start again.

## What I updated

The project started as a group project. Our first version already had the four roles, registration, the waitlist, QR codes, calendar files and CSV export. I then took it further:

| Area | Group version (Fall 2025) | My update (December 2026) |
|---|---|---|
| Finding events | Search, category and department filters, sorting | Added a **date filter** and a **month calendar view** |
| Waitlist | Students could join and leave | The first waiting student now **gets the seat automatically** when someone cancels |
| Organizer dashboard | Event lists and totals | Added a **chart of seats filled** for each event |
| Saved data | Lost after a page refresh | **Stays after a refresh** |
| Trying the app | Login window only | **One-click demo** for each role |
| Design | Plain white and black | New **blue and yellow design** with campus photos, tested at desktop and phone size |
| Code | RSVP rules inside the page code | RSVP rules in **separate functions that can be tested** |
| Testing | None in the project files | **15 unit tests and 51 browser checks**, all passing |

### Problems I fixed

- Event dates were shown one day early in U.S. time zones.
- Cancelling after check-in changed the waitlist count instead of the registered count.
- A checked-in student was still listed as "registered".
- "Save as Draft" sent the event for approval.
- A shared event link opened the home page, not the event.

## Screenshots

**Calendar view**

![Calendar view](images/calendar.png)

**Event details and check-in QR code**

![Event details and QR code](images/student.png)

**Organizer dashboard**

![Organizer dashboard](images/organizer.png)

**Admin dashboard**

![Admin dashboard](images/admin.png)

## Limits and next steps

This is a front-end demo with sample people and events. It has no server, so the login is simulated and no emails are sent. My next steps are a database, real university login, email reminders and a camera QR scanner.

## About this repository

This page shows the live app, screenshots and report. The source code is in a private repository, and I can share it on request.

Photo and code credits are in [CREDITS.md](CREDITS.md). This is a student project and not an official University of Michigan website.

**Nabonita Das** · [GitHub](https://github.com/Nabonita-Das) · [LinkedIn](https://www.linkedin.com/in/nabonita-d-1337b6269/)

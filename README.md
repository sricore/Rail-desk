# RailDesk — Railway Ticket Booking Simulation

A static academic mini project built with HTML, CSS and JavaScript. Check simulated availability, calculate fares, book tickets, search reservations and cancel tickets. No backend, payment or real railway service.

**we use netlify for deploy our project for custom domain**

website link - https://raildesk.netlify.app

## Run
Open `index.html` in a modern browser. For a consistent local origin, optionally run `python -m http.server 8000` and open `http://localhost:8000/`. Python is only an optional static file server, not application logic.

## Deploy on GitHub Pages
Create a public repository named `railway-ticket-booking`, upload the contents of this folder to `main`, then enable Settings → Pages → Deploy from a branch → main → / (root). Share the repository and generated Pages URL. A ZIP is not a GitHub Import Repository URL; upload extracted files instead.

## Rules
- Three fictional services, three travel classes. Capacity per train/date/class: SL 40, 3A 24, 2A 12.
- Fare = (illustrative base fare × class multiplier + INR 20 service fee) × number of seats. Multipliers: 1, 2, 3 respectively.
- 1–6 seats per reservation; current/future dates only. Confirmed reservations reduce availability; cancellation restores seats once. No payments or actual ticket/refund processing.
- Local browser storage, not a shared database. Booking IDs are simulation IDs; clearing data resets them. Do not enter sensitive personal information. No concurrent-user or multi-tab coordination.

## Tests
`node test.js` runs the core logic tests (Node.js is optional, only for testing). Browser screenshots are in `screenshots/`.

# IT.tickets

IT.tickets is a browser-based help desk prototype built for an Information Systems course. It lets employees submit and track support requests and gives IT staff a place to manage tickets and record supplies used on each job.

## Features

- Submit tickets, set priorities, and follow progress in My Tickets.
- Post replies and track tickets through Open, In Progress, Waiting on User, and Resolved.
- Filter the admin queue by All Pending Tickets, Assigned to Me, or Unassigned.
- Add a resolution note when closing a ticket. The ticket owner can reopen it if the issue returns.
- Record equipment or supplies used on a ticket. Inventory updates immediately and blocks quantities above available stock.

## Getting started

1. Download or clone this repository.
2. Open `sp.html` in Microsoft Edge or Google Chrome. No build step is required.
3. Create a synthetic requester account to submit and track tickets.
4. Create a synthetic IT admin account using the demo PIN provided by the project team to manage tickets and inventory.

## Demo workflow

1. As an IT admin, add 5 USB-C cables in **Inventory & Supplies**.
2. As a requester, submit a ticket for a laptop that will not charge.
3. As an IT admin, open the ticket in **Pending Tickets** and try to record 6 cables. The app should explain that only 5 are available.
4. Record 2 cables. The inventory should show 3 remaining and display **Low Stock**.
5. Resolve the ticket with a note. Sign in as the requester to read the note and try reopening the ticket.

## Data and reset

The app saves accounts, tickets, and inventory in browser local storage. Use the same browser profile and file location to reopen your demo data. For a clean run, use a separate browser profile or clear the app's local storage. Clearing storage removes the saved demo records.

## Testing and limitations

Twelve test cases passed in headless Microsoft Edge, covering ticket workflows, input validation, queue filtering, persistence, and the last unit of stock.

Use fictional accounts and sample tickets. Sign-in and role checks run in the browser, and records do not sync between devices. A shared deployment would need server-side authentication, permissions, and storage.

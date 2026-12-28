# Path4Paws

A street animal rescue and adoption website.

## Overview

Injured or endangered street cats and dogs often get no help because people do not know whom to contact. Path4Paws connects the people who find these animals, the shelter that manages the process and the people who adopt them.

## Tech Stack

| Part | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js (Express) |
| Database | PostgreSQL |

## Database

| Table | What it stores | Linked to |
|---|---|---|
| `users` | Name, email, phone, password hash, role (user, admin) | — |
| `reports` | Photo, location, description, phone, status | `users` (empty for guests) |
| `animals` | Name, species, details, adoption status | `reports` |
| `adoption_requests` | Applicant's message, phone, status | `users`, `animals` |

### Data Rules

- Primary and foreign keys keep the tables connected.
- Each email address is unique.
- Guests must give a phone number with a report.

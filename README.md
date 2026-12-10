# Travel Pakistan: REST API

Backend for **Travel Pakistan**, a tourism platform that connects travellers with tour organizers across Pakistan. Built as our **final year project at NUST** (BSCS, 2023).

Frontend: [travel-pakistan-web](https://github.com/uzair-khalid/travel-pakistan-web) · Live demo: [travel-pakistan-web.vercel.app](https://travel-pakistan-web.vercel.app)

## Features
- **Users and organizers:** sign-up and sign-in with bcrypt-hashed passwords, plus organizer registration and profiles
- **Tours:** organizers create tours; travellers search, view and purchase them, and can cancel bookings
- **Private tours with bidding:** travellers post a custom trip request, and organizers place bids on it
- **Tour suggestions:** a "suggest me a tour" endpoint based on the traveller's preferences
- **Reviews and queries:** reviews for organizers, plus a contact/query system
- **Dashboards:** aggregated stats for the organizer and admin dashboards (sales, users, top tours and top organizers)

## Tech stack
Node.js · Express · MongoDB · Mongoose · bcrypt.js · Morgan · ESLint (Airbnb style)

## Project structure
```
├── index.js          # app entry: DB connection, middleware, auto-loads all routes
├── routes/           # Express routers, mounted under /api
├── controllers/      # request handlers / business logic
├── models/           # Mongoose schemas (user, organizer, tour, privateTour, review, ...)
└── helpers/          # auth middleware and error handlers
```

## API overview (all under `/api`)
| Area | Example endpoints |
|---|---|
| Auth | `POST /sign-up`, `POST /sign-in` |
| Tours | `GET /tours`, `GET /search-tours`, `GET /top-tours`, `POST /create-tour` |
| Bookings | `POST /purchase-tour`, `POST /cancel-booking`, `GET /purchased-tours/:userId` |
| Private tours | `POST /create-private-tour`, `POST /bid-private-tour`, `POST /book-private-tour` |
| Organizers | `GET /organizers`, `GET /top-organizers`, `GET /organizer-dashboard/:organizerId` |
| Reviews & queries | `POST /create-review`, `GET /reviews/:organizerId`, `POST /create-query` |
| Admin stats | `GET /widgets-data`, `GET /users-graph`, `GET /organizers-graph` |

## Run locally
```bash
npm install
# create a .env file with:
#   DATABASE=<your MongoDB connection string>
#   PORT=8000
npm start
```
The API runs at `http://localhost:8000/api`.

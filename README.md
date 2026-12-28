# SplitMate

An app for splitting expenses on trips. You create a trip, add your friends, log who paid
for what, and it works out who owes whom.

Live: https://split-mate-zeta.vercel.app/

## What you can do

- Register and log in (JWT)
- Send and accept friend requests
- Create a trip with registered users
- Add, edit and delete expenses, with a category and the people it is split between
- See a split matrix for each trip: who owes whom, and how much
- See charts: your spending by category, your share in your last five trips, and each
  member's share within a trip
- See your balance with each friend

## How the balances work

Each trip stores a balance matrix with one row and one column per member. When an expense is
added, the matrix is updated for the people involved. When an expense is edited or deleted,
the matrix is rebuilt from the remaining expenses. The pages that show balances just read
the matrix.

## Built with

- Frontend: React with Vite, Recharts for the charts
- Backend: Node.js, Express, MongoDB with Mongoose
- Hosting: backend on Render, frontend on Vercel

## Running it

Backend:

```bash
cd server
npm install
npm run dev
```

It needs a `.env` file with `MONGO_URI`, `JWT_SECRET` and `PORT`.

Frontend:

```bash
cd frontend
npm install
npm run dev
```

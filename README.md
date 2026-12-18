# Fun Facts Journal

A multi-page React app for browsing, searching and saving short "fun fact" articles. It talks to a REST API (`json-server`) to read, create and delete entries.

## Features

- List of all entries, plus a detail page for each one
- Search by title
- Bookmarks page that lists saved entries
- Add new entries with a form, and delete entries
- Client-side routing with React Router, including URL parameters and a 404 page

## Tech stack

React 19 · React Router 7 · Vite · json-server (mock REST API)

## Running it locally

```bash
git clone https://github.com/sandroparuna44/mziuri-project-3.git
cd mziuri-project-3
npm install
npm run server   # starts the API on http://localhost:3000
npm run dev      # in a second terminal: starts the app
```

## Routes

| Path | Page |
|---|---|
| `/entries` | All entries |
| `/entries/:topicId` | One entry |
| `/entries/search?q=` | Search results |
| `/entries/new` | Add an entry |
| `/bookmarks` | Saved entries |

## What I learned

- Nested routes, URL params and search params in React Router
- Fetching data from a REST API with GET, POST and DELETE requests
- Managing loading and empty states

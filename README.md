# MongoDB & Mongoose

Practice projects for learning MongoDB with Mongoose — from basic CRUD and schema validation to an Express chat app and modeling relationships between collections.

## Overview

This repository collects three separate learning projects, each in its own folder with its own `package.json`. They were built while learning how Mongoose connects Node.js applications to MongoDB: defining schemas and models, running queries, validating data, building a small server-rendered web app, and modeling one-to-many relationships with references and embedded documents.

There is no single app at the repository root — pick a folder below and run it on its own.

## Topics Covered

### `MONGO/` — Mongoose basics

- Connecting to a local MongoDB server with Mongoose (`index.js`, database `test`)
- Defining a schema and model (`User` with `name`, `email`, `age`)
- Inserting single and multiple documents (`save()`, `insertMany()`)
- Querying with `find()`, `findOne()`, and `findById()`, including filter operators such as `$gt`
- Updating with `updateOne()`, `updateMany()`, `findOneAndUpdate()`, and `findByIdAndUpdate()`
- Deleting with `deleteOne()`, `deleteMany()`, `findOneAndDelete()`, and `findByIdAndDelete()`
- Schema validation in `books.js` (database `amazon`): `required`, `maxLength`, `min` with a custom error message, `default`, `enum`, an array field, and `runValidators` on update

### `MongoExpress/` — Express + Mongoose chat app

A small server-rendered "mini WhatsApp" style app backed by the `fakewhatsapp` database:

- List all chats (`GET /chats`), create a chat (`GET /chats/new`, `POST /chats`)
- Edit a chat's message (`GET /chats/:id/edit`, `PUT /chats/:id`) and delete a chat (`DELETE /chats/:id`), using `method-override` for PUT/DELETE from HTML forms
- EJS views (`views/index.ejs`, `views/new.ejs`, `views/edit.ejs`) and static CSS (`public/style.css`)
- A `Chat` model (`models/chat.js`) with required `from`, `to`, and `created_at` fields and a 50-character limit on `msg`
- Custom error handling: an `ExpressError` class, an async wrapper for route handlers, and error-handling middleware that also handles Mongoose validation errors
- Seed data in `init.js` (10 sample chats)

### `RELATIONSHIPS IN MONGODB/` — Modeling relationships

Standalone scripts (database `relationDemo`) demonstrating relationship patterns:

- `Models/user.js` — embedded subdocuments: a user with an array of addresses
- `Models/posts.js` — one-to-many with references: posts referencing their author via `ObjectId` and `ref`
- `Models/customer.js` — references with `populate()` (customers and their orders), plus Mongoose `pre`/`post` middleware on `findOneAndDelete` that deletes a customer's orders when the customer is deleted

## Tech Stack

| Technology | Used for |
| --- | --- |
| Node.js | Runtime for all scripts and the Express app |
| MongoDB | Local database server |
| Mongoose | Schemas, models, queries, validation, relationships |
| Express | Web server in `MongoExpress/` |
| EJS | Server-side templates in `MongoExpress/` |
| method-override | PUT/DELETE requests from HTML forms in `MongoExpress/` |

## Project Structure

```text
MongoDB-Mongoose/
├── MONGO/
│   ├── index.js          # User model CRUD examples (database: test)
│   ├── books.js          # Book schema validation examples (database: amazon)
│   └── package.json
├── MongoExpress/
│   ├── index.js          # Express app and chat routes (port 8080)
│   ├── init.js           # Seed script: inserts 10 sample chats
│   ├── ExpressError.js   # Custom error class
│   ├── models/
│   │   └── chat.js       # Chat schema and model
│   ├── views/
│   │   ├── index.ejs     # All chats
│   │   ├── new.ejs       # New chat form
│   │   └── edit.ejs      # Edit chat form
│   ├── public/
│   │   └── style.css
│   └── package.json
├── RELATIONSHIPS IN MONGODB/
│   ├── Models/
│   │   ├── user.js       # Embedded addresses example
│   │   ├── posts.js      # User/post references example
│   │   └── customer.js   # Customer/order references, populate, middleware
│   └── package.json
└── README.md
```

## Prerequisites

- [Node.js](https://nodejs.org/) and npm
- [MongoDB](https://www.mongodb.com/try/download/community) installed and running locally. All scripts connect to `mongodb://127.0.0.1:27017` (the database name differs per project, as noted above). The databases are created automatically by MongoDB on first write — no manual setup is needed.

No environment variables are used; the connection strings are written directly in the code.

## Getting Started

Each folder is independent, so install dependencies inside the folder you want to run.

### MongoExpress chat app

```bash
cd MongoExpress
npm install
node init.js     # optional, one-time: insert the 10 sample chats
npm start        # runs: node index.js
```

Then open <http://localhost:8080/chats> in your browser (the root route `/` only returns a plain-text "Root is working!" message). The server listens on port **8080**.

### MONGO basics

```bash
cd MONGO
npm install
npm start        # runs: node index.js  (User CRUD examples)
node books.js    # Book validation examples
```

Results are printed to the terminal. These scripts insert, update, and delete documents in the local `test` / `amazon` databases when they run.

### Relationships examples

```bash
cd "RELATIONSHIPS IN MONGODB"
npm install
node Models/user.js
node Models/posts.js
node Models/customer.js
```

Each script connects to the `relationDemo` database, runs its example, and prints results to the terminal.

## Notes & Limitations

- This is a **practice/learning repository**, not a production application. There is no authentication, no tests, and no deployment setup.
- A **local MongoDB server is required**; nothing here connects to a hosted database, and connection strings are hardcoded to `mongodb://127.0.0.1:27017`.
- The example scripts run their inserts/updates/deletes as soon as they start, and some use hardcoded document IDs from the author's local database (for example in `MONGO/index.js`, `MONGO/books.js`, and `Models/customer.js`). On a fresh database those specific lookups/updates/deletes will simply match nothing — edit the IDs if you want to try them against your own data.
- Running `MongoExpress/init.js` more than once inserts the sample chats again (it does not clear existing chats first), so duplicates will appear.
- The `GET /chats/:id` route renders the edit page for that chat; there is no separate read-only chat detail page.

## Future Improvements

- Move the MongoDB connection string into an environment variable (e.g. with `dotenv`) so the projects can point at a hosted database such as MongoDB Atlas
- Make the seed script clear existing chats before inserting, so it can be re-run safely
- Add input validation feedback in the chat forms instead of only returning an error message
- Add a dedicated show page for a single chat
- Add basic tests for the models and routes

## Author

**Muhammad Hilal**

- GitHub: [github.com/MuhammadHilal072](https://github.com/MuhammadHilal072)
- LinkedIn: [linkedin.com/in/muhammad-hilal-376197359](https://www.linkedin.com/in/muhammad-hilal-376197359/)

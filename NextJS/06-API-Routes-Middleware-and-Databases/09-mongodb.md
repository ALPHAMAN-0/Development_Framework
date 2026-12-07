# 6.9 Connecting MongoDB

> **In one line:** To use **MongoDB** in Next.js, install the `mongodb` driver, keep the connection string in **`MONGODB_URI`** in `.env.local`, create **one shared client** in a `lib/` file, and use it from Route Handlers or Server Components.

## Simple idea

Connecting to a database is like making a phone call: dialing takes time. You do not hang up and dial again for every sentence. You keep one call open and talk through it. The `lib/mongodb.js` file keeps that one call open for the whole app.

## Key points

- **MongoDB** is a NoSQL database that stores **documents** (JSON-like objects) in **collections**. On **MongoDB Atlas** (its cloud), create a cluster and a database user, allow your IP address, and copy the connection string.
- Install the official driver: `npm install mongodb`.
- Put the string in `.env.local`, which git ignores: `MONGODB_URI=mongodb+srv://<user>:<password>@<cluster-host>/` and `MONGODB_DB=user_data_db`. Never commit it, and never give it the `NEXT_PUBLIC_` prefix ([Chapter 7](../07-Authentication-and-Security/README.md)).
- Create the client **once** and reuse it. In development, hot reload runs your modules again, so keep the client on `globalThis`, or every save opens new connections.
- Database code runs **on the server only**: Route Handlers, Server Components and Server Actions. Never in a Client Component.

## Step 1: one shared connection

```js
// lib/mongodb.js
import 'server-only' // build error if a Client Component imports this file
import { MongoClient } from 'mongodb'

const uri = process.env.MONGODB_URI
if (!uri) throw new Error('Add MONGODB_URI to .env.local')

// One connection for the app. In dev, keep it on globalThis so hot reload reuses it.
const clientPromise = globalThis._mongoClientPromise ?? new MongoClient(uri).connect()
if (process.env.NODE_ENV !== 'production') globalThis._mongoClientPromise = clientPromise

export async function getDb() {
  const client = await clientPromise
  return client.db(process.env.MONGODB_DB)
}
```

## Step 2: Route Handlers to save and read

```js
// app/api/data/route.js
import { getDb } from '@/lib/mongodb'

export async function POST(request) {
  try {
    const { data } = await request.json()
    const db = await getDb()
    await db.collection('user_data_collection').insertOne({ data })
    return Response.json({ message: 'Data saved successfully!' }, { status: 201 })
  } catch (error) {
    console.error('Save Data Error:', error) // details stay in the server log
    return Response.json({ error: 'Failed to save data.' }, { status: 500 })
  }
}

export async function GET() {
  const db = await getDb()
  const items = await db.collection('user_data_collection').find({}).toArray()
  return Response.json(items)
}
```

GfG uses two URLs, `/api/saveData` and `/api/getAllData`. One URL with two methods is cleaner (6.3). GfG's page is a Client Component whose two buttons call this API with `fetch`.

Output: type a value, click "Save Data", then "Get All Data". The list shows every saved value.

## Step 3 (optional): read in a Server Component

A Server Component runs on the server, so it can read the database directly, with no API in between.

```jsx
// app/data/page.js
import { Suspense } from 'react'
import { getDb } from '@/lib/mongodb'

async function DataList() {
  const db = await getDb()
  const items = await db.collection('user_data_collection').find({}).toArray()
  return <ul>{items.map((item) => <li key={item._id.toString()}>{item.data}</li>)}</ul>
}

export default function Page() {
  return <Suspense fallback={<p>Loading...</p>}><DataList /></Suspense>
}
```

With Cache Components on (the default in new apps), a database read must sit inside `<Suspense>`, or be cached with `'use cache'`.

**Fixes to GfG:** GfG's client has no development cache, so each hot reload opens another client and connections pile up. GfG also sends `error.message` to the browser: log details on the server and send a general message.

## Remember for interviews

- One `MongoClient` per server process, kept on `globalThis` in development.
- `MONGODB_URI` lives in `.env.local`, server-only, never `NEXT_PUBLIC_`.
- Use the database from Route Handlers, Server Components or Server Actions, never from Client Components.
- `_id` is an `ObjectId`. Call `toString()` before using it as a key or passing it to a Client Component.

---

Source: [Integrate MongoDB in Next.js](https://www.geeksforgeeks.org/nextjs/how-to-integrate-mongodb-in-next-js/)

Previous: [6.8 Edge Functions and Middleware](08-edge-functions-and-middleware.md) | [Chapter 6 home](README.md) | Next: [6.10 Summary and Practice](10-summary-and-practice.md)

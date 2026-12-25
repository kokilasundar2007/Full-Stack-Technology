# Express

## What is it?
Express is a small framework (ready-made structure and tools) for building web servers with Node.js.

## Why use it?
You write less code to build a server.

## Key ideas
- **Route:** decides what happens when a user visits an address.
- **Middleware:** a step each request passes through, such as a login check.

## Try it
Run `npm install express`, save as `server.js`, run `node server.js` and open http://localhost:3000.
```js
const express = require("express");
const app = express();
app.get("/", (req, res) => res.send("Hello from Express"));
app.listen(3000);
```

## Strengths and limitations
- **Strength:** simple and flexible.
- **Limitation:** large projects need you to organise the code yourself.

## Learn more
https://expressjs.com


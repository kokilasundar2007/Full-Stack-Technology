# Full-Stack-Technology
A study report on Node.js, Express, Angular, React and MongoDB, covering key ideas, strengths, limitations, a comparison and how they work together.
# 📘 Study Report: Node.js, Express, Angular, React and MongoDB

**Prepared by:** Kokila S· December 2026

## 📌 Introduction

This report studies five technologies used to build web applications. Together they cover the frontend (what the user sees), the backend (the logic on the server) and the database (where data is stored). All of them can be used with JavaScript or TypeScript, so one developer can work across the whole application.

## 📂 Topics

1. [Node.js](01-nodejs/README.md)
2. [Express](02-express/README.md)
3. [Angular](03-angular/README.md)
4. [React](04-react/README.md)
5. [MongoDB](05-mongodb/README.md)

## 📊 Comparison

| Technology | Type      | Layer    | Best for                       |
|------------|-----------|----------|--------------------------------|
| Node.js    | Runtime   | Backend  | Running JavaScript on a server |
| Express    | Framework | Backend  | APIs and web servers           |
| Angular    | Framework | Frontend | Large, structured applications |
| React      | Library   | Frontend | Flexible, interactive screens  |
| MongoDB    | Database  | Data     | Flexible document data         |

## 🔄 How They Work Together

1. The user clicks something in the React or Angular app.
2. The app sends a request to the Express server, which runs on Node.js.
3. The server reads or saves data in MongoDB.
4. The result goes back and the screen updates.

With React this combination is called the **MERN** stack, and with Angular it is called the **MEAN** stack.

## ✅ Conclusion

Node.js and Express handle the server, MongoDB stores the data, and React or Angular builds the interface. A project normally picks one of React or Angular. React suits those who want flexibility, while Angular suits those who want a ready-made structure.

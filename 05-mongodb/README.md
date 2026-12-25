# MongoDB

## What is it?
MongoDB is a database, where an application stores its data. It saves data as documents that look like JSON.

## Why use it?
Documents can have different fields, so the design is easy to change.

## Key ideas
- **Document:** one record, such as one student.
- **Collection:** a group of documents.
- **Database:** a group of collections.

## Try it
In the MongoDB Shell (`mongosh`):
```js
use college
db.students.insertOne({ name: "Asha", course: "Web Development" })
db.students.find()
```

## Strengths and limitations
- **Strength:** flexible and works naturally with JavaScript.
- **Limitation:** highly connected data may suit a SQL database better.

## Learn more
https://www.mongodb.com/docs


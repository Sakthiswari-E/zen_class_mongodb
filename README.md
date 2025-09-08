# Zen Class MongoDB Project

This project contains the MongoDB database design for the **Zen Class Programme**.

## Collections

- `users` – stores student details
- `codekata` – problems solved by users
- `attendance` – attendance status for each class
- `topics` – topics taught on specific dates
- `tasks` – tasks assigned to students
- `company_drives` – placement drive details
- `mentors` – mentor details with mentee count

## Queries

1. Find all the topics and tasks taught in the month of October:

```js
db.topics.find({
  date: { $gte: ISODate("2020-10-01"), $lte: ISODate("2020-10-31") },
});

db.tasks.aggregate([
  {
    $lookup: {
      from: "topics",
      localField: "topic_id",
      foreignField: "_id",
      as: "topic_details",
    },
  },
  {
    $match: {
      "topic_details.date": {
        $gte: ISODate("2020-10-01"),
        $lte: ISODate("2020-10-31"),
      },
    },
  },
]);
arkdown;
```

2. Find all company drives between 15-Oct-2020 and 31-Oct-2020:

```js
db.company_drives.find({
  drive_date: { $gte: ISODate("2020-10-15"), $lte: ISODate("2020-10-31") },
});
```

3. Find all the company drives and students who are appeared for the placement.

```js
db.company_drives.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "student_ids",
      foreignField: "_id",
      as: "appeared_students",
    },
  },
]);
```

4. Find the number of problems solved by the user in codekata

```js
db.codekata.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "user",
    },
  },
  {
    $project: {
      "user.name": 1,
      problems_solved: 1,
    },
  },
]);
```

5. Find all the mentors with who has the mentee's count more than 15

```js
db.mentors.find({
  mentee_count: { $gt: 15 },
});
```

6. Find the number of users who are absent and task is not submitted between 15 oct-2020 and
31-oct-2020

```js
db.attendance.aggregate([
  {
    $match: {
      date: { $gte: ISODate("2020-10-15"), $lte: ISODate("2020-10-31") },
      status: "absent",
    },
  },
  {
    $lookup: {
      from: "tasks",
      localField: "user_id",
      foreignField: "user_id",
      as: "user_tasks",
    },
  },
  {
    $match: { "user_tasks.submitted": false },
  },
  {
    $count: "absent_and_not_submitted",
  },
]);
```

## How to Run

- Start MongoDB server (mongod) and connect using **mongosh.**

- Create database: **use zen_class**

- Insert documents into collections (db.users.insertOne({...}), etc.).

- Run the above queries to get results.

## Summary

This project covers:

- Database design for Zen Class programme

- CRUD operations

- Aggregation queries for analytics

# Zen Class MongoDB Task

This project contains the MongoDB database design for the **Zen Class Programme**.

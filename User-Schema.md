For the Users instance in AppSync, the schema is defined as follows:

## id: ID!

Auto generated user ID. Primary key.

## people: [People]

An array consisting of the two people in the couple.

`People` will be defined as follows:

```
name: String!
age: Int!
```

## location: String!

The location of the users. Will be represented in the database as an **ISO 6709 string**

## aboutUs: String

The "About Us" section of the user's profile.

## propicUrl: String

The S3 url that the user's profile picture resides in.

## picUrls: [String]

An array of other pictures the user may have uploaded.

## interests: [String]

A list of interests the user has. Will feature an "autocomplete" like input in the front end.

## questions: [Question]

A list of completed questions from the user.

`Question` is defined as follows:

```
question: String
answer: String
```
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

## relationshipStatus: String!

A string that's either "Dating", "Engaged", or "Married". Maybe they'll be more in the future, who knows.

## location: String!

The location of the users. Will be represented in the database as an **ISO 6709 string**

## aboutUs: String

The "About Us" section of the user's profile.

## propicUrl: String

The S3 url that the user's profile picture resides in.

## otherPicUrls: [String]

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

# Example

Here's an example of the object we get from AppSync:

```
const dummyUser = {
  people: [
    {
      name: 'Matthew',
      age: 31,
    },
    {
      name: 'Marlee',
      age: 30,
    },
  ],
  relationshipStatus: 'Married',
  location: 'ISOLOCATIONHERE',
  description:
    'Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laboru',
  propicUrl:
    'https://webstyle.unicomm.fsu.edu/3.2/img/placeholders/ratio-3-4.png',
  otherPicUrls: [],
  interests: ['Smoking', 'Drinking', 'Partying'],
  questions: [
    {
      question: 'Pepsi or Coke?',
      answer:
        "Bruh who drinks Coke unironically? Haha! I'd rather drink cyanide!",
    },
    {
      question: "What's your favorite time of day?",
      answer:
        "Bruh that's easy bruh!! 4 am. I absolutely love monching on a burger at 4 am dawg!!",
    },
    {
      question: 'McDonalds or BK?',
      answer:
        "McDonald's cheesy 🧀 bacon 🥓 fries 🧀 featuring the chain's ⛓️ signature French fries🍟 topped ⬆️ with a cheddar cheese 🧀 sauce and applewood 🍎🌳 smoked 💨 bacon 🥓 bits. The cheese 🧀 sauce delivered 🚛 a robust🔨, creamy cheddar 🧀 flavor that tended to overwhelm 😓 the distinctive flavor of McDonald's fries 🍟. Texture wise 🧠, it has a smooth, creamy consistency.",
    },
  ],
};
```
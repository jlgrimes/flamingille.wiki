This stack was developed by yours truly - while I am merely a college graduate, I believe having this application reside purely in the cloud is paramount to scalability. Plus, we have all of the cool things AWS provides as a bonus!

# Front End

The front end of Flamingille is done in [**React Native**](https://reactnative.dev/), a cross-platform development tool. Various UI libraries are interlaced within, and the React Native CLI compiles the RN app into fully-functional iOS and Android applications.

# Back End

Since this entire project is through AWS, all of these resources can be managed through the [AWS Console](console.aws.amazon.com/) (alternatively, the Amplify CLI).

The glue that ties all of our back end services together is [**AWS Amplify**](https://docs.amplify.aws/). Amplify is a nifty tool by Amazon that integrates lots of AWS technologies for us, so we don't have to worry about 60% of the hard stuff!

## User Authentication

User authentication is handled by [**Amazon Cognito**](https://aws.amazon.com/cognito/). Cognito also provides us an interface through Amplify to login, logout, sign up, and login through social providers through Javascript.

[Getting Started with Authentication with Amplify through Cognito](https://docs.amplify.aws/lib/auth/getting-started/q/platform/js)

## API

The back end of Flamingille is handled by [**AWS AppSync**](https://aws.amazon.com/appsync/). AppSync handles the interaction between database and application by providing an easy-to-use API. 

The API that AppSync provides is configured to use **GraphQL** as our query language of choice (cmon, REST is wayy outdated). The best part is, you can generate Javascript functions that perform your queries through the Amplify CLI. After editing the `schema.graphql` in AWS Console, we can now run

```
amplify codegen
```

to reconstruct the `graphql/` folder in our project directory. These newly-generated files contain exports to Javascript functions that run the queries specified in `schema.graphql`.

## Database

The data in Flamingille is stored in [**AWS DynamoDB**](https://aws.amazon.com/dynamodb/). Our Dynamo table is automatically hooked up with AppSync, so the queries we make to it via API impact the Dynamo data in real time.

GraphQL API endpoint is available in `/api/graphql`. To improve modularity and maintainability, each app/module is expected to define `resolvers.js` and `schema.js`. Currently only GraphQL queries are supported.

Typical resolver for a module looks like

```javascript
module.exports = {
    Query: {
        <query-name>(root, args, context, info) {
            ...
        },
        ... 
    }
};
```
For example, see [resolver for User app](https://github.com/jojanper/draal-jsapp/blob/master/src/apps/user/graphql/resolvers.js)

Example schema for User app looks like this

```javascript
const Base = require('../../../graphql/base');

const User = `
type User {
    id: ID!
    email: String,
    active: Boolean
}
extend type Query {
    user(id: ID): User
    users: [User]
}
`;

module.exports = () => [User, Base];
```
Base types are define [here](https://github.com/jojanper/draal-jsapp/blob/master/src/graphql/base.js).

The corresponding `index.js` is typically as follows
```javascript
const graphql = exports;

graphql.resolvers = require('./resolvers');
graphql.schema = require('./schema');
```

In module `src/graphql/resolvers.js`, the application resolvers are combined
```javascript
const { resolvers: UserResolvers } = require('../apps/user/graphql');
const { resolvers: AppXResolvers } = require('../apps/<app-x>/graphql');

module.exports = {
    Query: Object.assign({}, UserResolvers.Query, AppXResolvers.Query)
};
```

In module `src/graphql/index.js`, everything is finally combined into single exportable schema
```javascript
const { makeExecutableSchema } = require('graphql-tools');

const Base = require('./base');
const resolvers = require('./resolvers');
const { schema: UserSchema } = require('../apps/user/graphql');
const { schema: AppXSchema } = require('../apps/<app-x>/graphql');

const schema = makeExecutableSchema({
    typeDefs: [
        Base,
        UserSchema,
        AppXSchema
    ],
    resolvers
});

const graphql = exports;

graphql.schema = schema;
```

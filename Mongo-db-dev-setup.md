To have DB URI and name properly exported checkout [Environment Setup](https://github.com/Ledgy/TrainTrack#environment) step.

----

One should have mongodb instance running on port `27017`.

----

To reset fixtures in development, run this GraphQL query in the playground ([Link to playground](http://localhost:34567/.netlify/functions/graphql)):

```
{
  reloadFixtures
}
```

----

[Node Mongo 3.3 API](https://mongodb.github.io/node-mongodb-native/3.3/api/)
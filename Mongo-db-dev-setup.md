One should have mongodb instance running on port `27017`.

In alternative, one can run meteor on port `27016` which will run a mongo instance on port `27017`.

```
meteor --port 27016
```

----

To reset fixtures in development, run this GraphQL query in the playground:

```
{
  reloadFixtures
}
```
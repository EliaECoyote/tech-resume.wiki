# Project planning

## Frontend

- use [Reason Apollo](https://github.com/apollographql/reason-apollo) to manage client-side graphql queries and data
- interesting articles:
  - [rasonml with graphql](https://medium.com/open-graphql/reasonml-with-graphql-the-future-of-type-safe-web-applications-65be2e8f34c8)
- alternatives / considerations:
  - [reasonql to manage graphql queries](https://github.com/sainthkh/reasonql)
  - [reason apollo hooks](https://github.com/Astrocoders/reason-apollo-hooks)

## Backend

- ~~use [apollo server express](https://github.com/rricard/bs-graphql-bindings/tree/master/packages/bs-apollo-server-express) to manage graphQL and graphiQL apis through express~~ (Bindings are from bs-platform v1)
- ~~use graphql-tools and bs-graphql-tools to correctly define and manage a graphql schema~~
- ~~use node-postgres and write your own bindings in order to interact with the postgres database~~
- leverage reason native and ocaml ecosystem to integrate graphql and postgres
- use an ocaml postgres ORM for db management (such as [postgres-ocaml?](https://github.com/mmottl/postgresql-ocaml))
- interesting articles / repos:
  - ~~[spin up a reasonML node graphql server](https://blog.apollographql.com/exploring-reason-and-graphql-ff877df60d2a) ([repo](https://github.com/jbaxleyiii/authors-and-posts-reason))~~ (outdated!)
  - [spin up a native reasonML graphql server](https://www.strv.com/blog/guide-native-reasonml)
  - [simple sample of reason native graphql server](https://github.com/polacekpavel/graphql-reasonml-blog)
  - [ocaml graphql server](https://github.com/andreas/ocaml-graphql-server)
 - [thread for common postgres reasonML bindings](https://reasonml.chat/t/reason-and-databases/668/6?u=eliaecoyote)

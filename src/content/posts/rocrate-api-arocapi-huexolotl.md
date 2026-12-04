---
title: "From spec to running server: RO-Crate API 0.5 and 0.6, Arocapi 5 and Huexolotl"
description: The RO-Crate API specification reaches 0.6, Arocapi 5 is out, and Huexolotl joins CrateWorks as a server you can run as it is.
pubDate: 2026-12-04
author: John Ferlito
tags: [release, tools, ro-crate, api]
---

When we [announced CrateWorks](/blog/announcing-crateworks) in May, the RO-Crate API was a specification with a reference library. Since then the specification has reached 0.6, the library has had a major release, and a complete server built on that library has joined the workbench.

## The specification, now at 0.6

The [RO-Crate API](https://ro-crate-api.crate-works.org) defines how a repository serves its crates over HTTP. Three things changed most between May and version 0.5, and 0.6 adds a fourth.

**Servers say what they support.** A client can ask any server for its `/capabilities`: which filters, facets and sorts it has, whether it can search a map, and which extensions it supports. A portal can build its search page from the answer.

**Search works the same way everywhere.** The specification now defines how words match, how advanced queries are written, what a date means and how facets are counted. Before, much of that was left to whichever search engine a server used.

**Depositing is defined.** A client can send a complete RO-Crate, metadata and files together, and the server publishes it as one unit. Deposit is optional, so a read-only archive can still implement the API.

**Each endpoint has its own sorts.** This is the change in 0.6. In 0.5, one list of sorts covered both browsing records and searching them, so a server couldn't offer a sort that only one of them supported. The sorts for files were fixed by the specification. Now a server declares the sorts for records, files and search separately, and a portal can build each sort menu from the list that applies.

Several of these changes break existing servers and clients. The [changelog](https://github.com/crate-works/ro-crate-api/blob/main/CHANGELOG.md) says what to do about each one. Arocapi 5 and Huexolotl, described below, implement 0.5.

## Arocapi 5

[Arocapi](https://arocapi.crate-works.org) implements the specification as a Fastify plugin. You add it to your own app, and it serves the API's routes from your data.

- **Choose your storage.** Serve files from OCFL, S3 or a plain directory, or write your own backend.
- **Choose your search.** Use OpenSearch, or Postgres if you would rather not run a search cluster.
- **Access rules are enforced for you.** You decide who can see a record and who can read its files. Arocapi applies those decisions on every route.

There are two things to know before you start. Arocapi doesn't support deposit yet, so for now you load the database and search index yourself. Version 5 is also a big change from version 4: Express support is gone, Postgres 18 is required, and storage, search and access are all configured differently. The [documentation](https://arocapi.crate-works.org/getting-started/install/) covers version 5.

## Huexolotl

[Huexolotl](https://github.com/crate-works/huexolotl) is the new name for ldacapi, the server built for the [Language Data Commons of Australia](https://www.ldaca.edu.au/). It has moved to CrateWorks, and you can run it too.

Arocapi leaves the choices to you. Huexolotl makes them:

- Crates are stored in [OCFL](https://ocfl.io/), with every version kept.
- Search runs on OpenSearch.
- A background worker does the indexing, and admin pages show how it's going.
- Users sign in through a provider such as CILogon, and [REMS](https://github.com/CSCfi/rems) decides who can read restricted material.
- [Oni](https://github.com/crate-works/oni) is the web front end.

A Docker Compose setup runs all of that on one host, apart from the sign-in provider and REMS, which you connect to.

Huexolotl expects your metadata to follow the LDaC profile: collections and objects that don't declare it aren't indexed. If your crates use a different profile, start from Arocapi instead.

## Which one do I want?

- **Run Huexolotl** if your crates follow the LDaC profile and its choices suit you.
- **Add Arocapi to your own app** if you want different storage, search, metadata or access rules.
- **Implement the specification** if you already have a repository, or don't work in Node.js.

Whichever you choose, clients that speak the same version of the API can talk to it. All three are developed in the open on [GitHub](https://github.com/crate-works), and issues and pull requests are welcome.

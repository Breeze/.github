# Breeze

Rich data management for JavaScript, TypeScript and .NET applications. Query your data as
object graphs, cache it on the client, track changes, validate against one model, and save
everything in a single transaction. Breeze clients talk to any service that speaks HTTP and JSON.

Breeze is built by [IdeaBlade](https://www.ideablade.com/).

## Start here

| | |
|---|---|
| [**breeze‑client‑v3**](https://github.com/Breeze/breeze-client-v3) | Breeze 3 for JavaScript and TypeScript: ESM-only, typed entities and queries, an entity class generator, and an Angular adapter. [Docs](https://breeze.github.io/breeze-client-v3/) |
| [**breeze‑server‑v3**](https://github.com/Breeze/breeze-server-v3) | The .NET server for Breeze: ASP.NET Core with EF Core or NHibernate, for .NET 8, 9 and 10. |
| [**ideablade‑validation**](https://github.com/Breeze/ideablade-validation) | A cross-platform rules engine for validation in TypeScript and .NET: define the rules once in portable JSON metadata, and validate live data with them continuously, on client and server, up to whole entity stores. With Angular, React and Breeze integrations, and any other data layer. On npm as [`ideablade-validation`](https://www.npmjs.com/package/ideablade-validation) and on NuGet as [`IdeaBlade.Validation`](https://www.nuget.org/packages/IdeaBlade.Validation). Version [0.2.1](https://github.com/Breeze/ideablade-validation/releases/tag/v0.2.1). |
| [**ideablade‑validation‑editor**](https://github.com/Breeze/ideablade-validation-editor) | A desktop editor for that validation metadata, for Windows, macOS and Linux: forms instead of raw JSON, in JSON, TypeScript or C# files, with the library's own checks, code completion in expressions, a regular expression tester, the rules in plain English to print or export as PDF, project files to share with the team, and models, properties and validators read from Breeze metadata and TypeScript and C# code. [Installers](https://github.com/Breeze/ideablade-validation-editor/releases) |
| [**temphire.angular**](https://github.com/Breeze/temphire.angular) | A complete line-of-business app on Angular 22, Breeze 3 and .NET 10: generated entities, sandboxed editing, one set of validation rules for client and server, multi-tenancy, OAuth 2.1 sign-in with roles through oidc-client-ts, and Quinn, an AI assistant that works through an MCP server: it answers questions about the data, and changes it once the user confirms. Runs in Docker: one image with server and client, and a Compose file that starts it next to SQL Server over HTTPS. |
| [**temphire.react**](https://github.com/Breeze/temphire.react) | The same app converted to React 19, with Mantine, React Router, TanStack Query, Zustand, Vite and the React Compiler, on the same server, plus a guide to React for Angular developers that maps the concepts side by side. |
| [**temphire.server**](https://github.com/Breeze/temphire.server) | The .NET server both TempHire apps share, as a git submodule: Breeze, EF Core and validation on save, multi-tenancy, OAuth 2.1 sign-in, and Quinn's MCP server, whose tools change data only once the user confirms (MCP elicitation). |
| [**ideablade‑docs**](https://github.com/Breeze/ideablade-docs) | An MCP server that gives AI assistants such as Claude Code the current docs and code of Breeze 3, IdeaBlade Validation and TempHire, in small passages instead of whole pages, so they write code against today's APIs rather than what they remember of Breeze 1.x and 2.x. Hybrid search with local Ollama embeddings and optional Claude reranking, OAuth 2.1 sign-in, an admin client for the sources, a Docker image that runs it all, and a Claude Code plugin with its skill. |
| [**northwind‑demo**](https://github.com/Breeze/northwind-demo) | One demo, several clients (Angular, Aurelia, React, Vue) and servers (.NET, Node). |

## Also here

- [breeze-client](https://github.com/Breeze/breeze-client): Breeze 2.x, still maintained, with adapters for AngularJS, Knockout and OData.
- [breeze.sharp](https://github.com/Breeze/breeze.sharp): Breeze for C#, F# and VB.NET clients.
- [breeze.server.node](https://github.com/Breeze/breeze.server.node): Breeze for Node servers.

## Moving from an older version

Coming from Breeze 2.x? See the [upgrade guide](https://github.com/Breeze/breeze-client-v3/blob/master/UPGRADE.md).
Still on DevForce? [TempHire](https://github.com/Breeze/temphire.angular) shows a
Silverlight/WPF app converted to the web, file by file.
Need help with an upgrade?  [IdeaBlade](https://www.ideablade.com/modernization/), the team behind
Breeze, modernizes older Breeze, DevForce and other .NET applications.

[Documentation](https://breeze.github.io/) · [Website](https://www.getbreezenow.com)

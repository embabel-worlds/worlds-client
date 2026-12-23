# worlds-client

**Job:** the client for the Embabel Worlds API, with no UI.

## Belongs here

- The API client and its types.
- The live-event (SSE) parser.
- The virtual-Cypher helpers.
- Tour parsing.
- `spec/`: the published OpenAPI documents (see below).

## Does not belong here

| If it is… | It goes in… |
|---|---|
| A Worlds-specific UI component that two or more apps reuse | [worlds-ui](https://github.com/embabel-worlds/worlds-ui) |
| A general-purpose control (button, table, tabs, editor…) | [Desk](https://github.com/liberation-data/desk): file an issue there |
| Any CSS, palette or design token | Desk (tokens) or worlds-ui (components) |
| Code only one app uses | that app |

If a change would add a second job to this repo, it belongs somewhere else. Ask before adding it.

## Who uses it

- [worlds-console](https://github.com/embabel-worlds/worlds-console)
- the Me app, in [appliance](https://github.com/embabel-worlds/appliance)
- [worlds-landing](https://github.com/embabel-worlds/worlds-landing), which reads `spec/` to build the API reference on worlds.embabel.com

## `spec/` is written by CI

The `publish-openapi` job in embabel/worlds writes `spec/worlds-openapi.json` and its `.meta.json` on every green main build. Don't edit them by hand: the next build overwrites them. `spec/README.md` explains the two documents there and why only the guarded one may generate a client. It mentions `npm run generate`: that generator arrives with the client code, so for now `spec/` is only read, by worlds-landing.

## Status

Being set up. The client code moves here from appliance-kit, as planned in [worlds-console#635](https://github.com/embabel-worlds/worlds-console/issues/635). Until then the client still lives in appliance-kit, and its consumers keep their current pins.

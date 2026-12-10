# Open standards and interoperability: content-hub-client

The content hub API contract, data-model enumerations and state machines.

This page lists what the project speaks today, what is planned, what was considered and does not apply, where someone else can extend it, and what proves each claim. The platform-wide list is [Standards we use](https://meddleware.dev/platform/standards). A row appears there in the same change that turns a standard on.

## Spoken today

- A documented HTTP API contract shared with content-hub-service

## Planned

- WebSub for the owned feed (Atom 1.0 is built and ships with the next hub release)

## Considered, not applicable

- none

## Extension points

- The API is the interface; the client is one implementation

## What proves it

- its unit tests
- the contract tests against the service

_Maintained centrally with the platform's interoperability map; changes go through it so every repository says the same thing._

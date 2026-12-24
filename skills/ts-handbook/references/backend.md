# Backend

The rules for a backend app. Names in the rules follow one aggregate, `Playlist`.

## Value objects

- One VO per concept, each in its own `.vo.ts`, even when it is a single line.
- Validation rules live in the schema. A concept VO builds on a base schema from `value-objects/shared/` and adds its brand and its own checks.
- The brand makes the compiler reject a `UserId` passed as a `PlaylistId`, so every concept gets its own brand even when two concepts share a base.

## Entities

- An entity is a `Schema.Class` with readonly fields.
- State transitions are methods on the entity that return a new instance. Name one `with<Field>` when it only sets that field, and give it a verb when it carries domain meaning, such as `archive` or `publish`.
- A transition that can break an invariant returns an `Effect` that fails with a domain exception.
- Business rules live on the entity; the use case loads, calls and saves.

## Exceptions

- One `Schema.TaggedError` per file, its tag equal to its class name.
- An exception lives in the layer of the code that fails with it. An invariant of an entity or VO fails with an exception in `domain/exceptions/`, and an outcome of a use case or an actor fails with one in `application/exceptions/<agg>/`.
- Every repository adapter fails with the one `InfrastructureException` in `domain/exceptions/infrastructure.exception.ts`, carrying the original error as `cause: Schema.Defect()`. The use case lets it through, and the controller answers 500. When the failure means something to the business, the use case turns it into a use-case exception instead. For example, an external catalogue being down becomes `CatalogueUnavailableException`, answered with 502.

## Ports and adapters

- A port is a `Context.Service` in `domain/repositories/`, named `<Concept>Repository`, an API client included. Its identifier string is the app and path, `"<app>/domain/repositories/PlaylistRepository"`, where `<app>` is the name of the app's folder.
- One port covers the concepts of an aggregate that share a dependency and a way of reaching it. A playlist's notes and credits, both files in its folder, are read through one `PlaylistFilesRepository`.
- A port declares only the methods some use case or actor calls. There is no generic base repository.
- Reads return entities: `Effect<Playlist>`, `Effect<Option<Playlist>>` or `Effect<ReadonlyArray<Playlist>>`. Writes take the whole entity and return `Effect<void>`; a delete takes only the id. Every method fails with `InfrastructureException` only. Business outcomes, such as a missing playlist, are the use case's to decide, so a port and its fake never change when a business rule does.
- An adapter is a file in `infrastructure/repositories/<agg>/` named `<technology>-<concept>.repository.ts` that exports one `layer`. A fake also exports its store, and may export a `layerFailing`. It maps rows to entities and back, and does nothing else: no business rules, no events, no decisions about absence. "Not found" is an empty `Option`, and the use case decides what it means.
- Every port has a fake beside its real adapter and a conformance suite both run; see [`testing.md`](testing.md).

## Domain services

- A domain service is a pure rule that no single entity owns, in `domain/services/<concept>.service.ts`. It spans several entities, or it stands on its own, such as parsing an imported playlist file.
- It holds pure functions over entities and VOs, with `R = never` and no port. The use case loads the entities and calls it.
- When the rule fits on one entity, it goes on that entity.

## Use cases

- One use case per file in `application/use-cases/<agg>/`, exported beside its request type. It is a function built with `Effect.fn("<name>")`, so every call shows up as a named span in traces.
- The request holds VOs, decoded by the controller. The use case's `E` therefore holds business failures and `InfrastructureException` only.
- It returns entities; the controller maps them to response DTOs.
- The body reads as a sequence of named steps. Lookups-or-fail and repeated error handling go into private helpers.
- A lookup that a second use case needs moves to its own file, beside the use cases of the aggregate it reads and named for what it returns. `application/use-cases/playlist/published-playlist.ts` gives a published playlist, or fails with the exception that says why there is none.
- A use case calls ports, actors, entities, domain services and shared lookups, never another use case.
- Code that needs the current time asks Effect's `Clock` instead of calling `Date.now()`, so tests can set the time with `TestClock`. The clock gets no port of its own, because `Clock` already plays that role.

## Actors

An actor owns state that outlives the request that created it, such as a live playback with its queue and a dropped connection to resume. State that a request can load, change and save belongs to an entity.

- One actor per `application/actors/<agg>/<name>.actor.ts`, a `Context.Service` exported beside its `layer`. It calls what a use case calls, except other actors.
- Its state is private, and changes to one instance run one at a time. Each exported operation takes the lock itself, so no internal function relies on its caller holding it.
- State transitions are pure functions from one state to the next, and the operation runs the effects around them.

## Controllers

- One controller per endpoint in `infrastructure/controllers/<agg>/`, paired one-to-one with a use case.
- A controller is an `Effect` that imports no HTTP framework. It takes the raw input as `unknown`, decodes it into the request with its request DTO, calls the use case, and returns `{ status, body }`.
- Every failure is mapped, and the result's `E` is `never`. The compiler rejects a controller that leaves a failure unmapped, so a new exception in a use case forces a decision here. An absent resource is a 404.
- The body is always a response DTO or an error DTO, success and failure alike, typed with `satisfies`. See [`dtos.md`](dtos.md).
- A `SchemaError` from decoding is the only validation path. Per-field rules belong to the VOs and their tests.

## Routes

- Apart from `main.ts`, which starts the server, `infrastructure/routes/<agg>.routes.ts` is the only code that imports the HTTP framework. It registers each path and method, runs the controller through the app's `ManagedRuntime`, and sends `{ status, body }` as it is.
- Each route has one in-process test; see [`testing.md`](testing.md).

## Composition

- `infrastructure/app.layer.ts` merges the production adapters and the actors into one `Layer`.
- `main.ts` builds the app's runtime from that layer, registers every routes file and starts the server. When the process receives `SIGTERM`, it disposes the runtime, which closes connections such as the database pool.

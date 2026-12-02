<!-- The shared backend review rules, kept in yieldstreet/platform-llm at sync/backend/.codacy/instructions/review.md and synced into every repo tagged type=backend. Edit them in platform-llm: the next sync overwrites every copy. A repository's own review rules belong in its CLAUDE.md. -->

# Backend review rules

These rules apply to every Willow Wealth backend repository. Comment where code the pull request adds or
changes breaks one. Leave code the pull request doesn't touch alone, unless the pull request adds a new
path into it, such as a new caller or endpoint: then check the rules hold on that path, and say in the
comment that the problem predates the pull request. A claim in the pull request description doesn't
settle a point, so check it against the code.

## Security

- **Investor endpoints check ownership.** An endpoint for investors (not an admin endpoint under the
  next rule, and not an `/internal/` one) that takes a user-owned id (an investor entity, an investor
  account, …) checks it belongs to the session user before using it, and returns the forbidden result
  when it doesn't.
- **Admin endpoints check the role their action needs.** An admin endpoint is one meant for staff rather
  than investors. Most sit under an `admin` path, but many don't, so judge by who the action is for. It
  requires a specific role: a constant from `yieldstreet.role.Roles`, or from the service's own `Roles`. A
  login alone isn't enough: investors log in too, and no gateway checks roles, so the service's own check
  is the only one.
  - Play: session-locator's `@RequiredRole(Roles.…)` or `@Restricted(role = Roles.…)`, on the action or
    its class. In play-core, Deadbolt's `@Restrict(@Group(Roles.…))`.
  - Spring: `@RolesAllowed(Roles.…)` on the controller or service method, or on its class, with JSR-250
    enabled (`@EnableMethodSecurity(jsr250Enabled = true)`). `hasRole(Roles.…)` works too.
    `hasAuthority(Roles.…)` and `@Secured(Roles.…)` never match, because session-locator adds a `ROLE_`
    prefix to every role, so they refuse everyone, staff included.
  - Lagom, websockets and anything else without annotations: a role check in code, such as
    `checkRole(…)`, `authenticate(request, Roles.…)` or `userContext.hasRole(Roles.…)`.

  Flag an admin endpoint whose only check is a login (`@Authenticated`, `@SubjectPresent`,
  `.authenticated()`, `@PreAuthorize("isAuthenticated()")`) or that has no check at all. Also flag one
  that relies, for a specific action, on a role every staff user holds (`Roles.Dashboard.VIEW`) or on a
  deprecated catch-all (`Roles.Legacy.YS_ADMIN`, `YS_ADMIN_RO`). An endpoint that lets through either the
  data's owner or a role, and a staff login or logout endpoint, are fine.
- **No secrets in the repository.** Keys, tokens and passwords go in SOPS or the secrets manager.
- **No sensitive data in logs.** Tokens, passwords, keys, account numbers and investor personal data
  stay out of log lines, including whole requests or headers logged by an HTTP client. Our own
  internal ids (a user, investor entity, investor account, payment or instruction id) aren't account
  numbers or personal data: they're fine to log and are how an incident gets traced, so don't flag them.
- **SQL uses bound parameters.** Never values concatenated or formatted into a query.

## Reliability and data integrity

Raise these as defects, not suggestions, even where one is the defect-level case of an Architecture
principle below.

- **Nothing is dropped silently.** Where new code skips, rejects, swallows or gives up on a piece of
  work (an event acked because its entity wasn't found, a task a full executor rejects, an exception
  caught inside a batch), something must retry or reconcile it, and someone must be able to tell. Flag
  it when nothing does; when "not found" is read as "not relevant" for an entity written
  asynchronously; when a whole dependency being down uses up each item's retry budget; and when a
  failed lookup comes back as "no value" (a missing field, a default). A log line alone isn't enough,
  but a deliberate skip logged with the item's id and counted or alerted is fine, as is a case the code
  makes impossible: don't flag those.
- **One change, one transaction.** Flag a change to one entity made in separately committed steps, where
  a later step failing leaves a state nothing retries or undoes; and a branch chosen from a read taken
  outside the transaction that acts on it. Work handed to an executor, queue or scheduler carries the
  entity's id and reloads it when it runs, rather than acting on the object captured when it was queued.
- **No remote call or heavy work while a transaction or connection is held.** It holds a pooled
  connection for the whole wait, so one slow dependency drains the pool, and a remote effect can't be
  rolled back. Flag a call to another service (HTTP, gRPC, its client), a message-broker send (a
  blocking `send(…).join()` too) or slow work (per-row crypto, mapping or serializing, file I/O, sleeps)
  inside `@Transactional`, a transaction template or `BEFORE_COMMIT` listener, a Play `jpaApi` or
  `jdbiApi` `*Transaction*` callback, a JDBI `withHandle`, `useHandle`, `inTransaction` or
  `useTransaction` callback (async ones too) or a hand-managed transaction, including via a method
  called from inside one. Count a call reached through an interface or router bean, or through an
  entity method handed a policy bean, and a joined inner `@Transactional` method or self-invocation. A
  call per item in a loop, or one made while holding a row lock (a pessimistic lock, a flushed write),
  is worse. Move the call before the transaction or after the commit, with an outbox where a remote
  effect must follow it. A call placed inside on purpose, so the local rows roll back when it fails, is
  still a violation: commit the row as pending, call with an idempotency key, then finish in a second
  short transaction.
- **An entity's rules hold on every path that changes it.** When a change adds or edits a command or
  guard on an entity with states, read its other commands alongside. Flag a restriction (forced,
  locked, frozen) that one command enforces and another that changes the same record doesn't; a new
  guard or early return that changes which states reach the checks below it; and an update to an
  in-flight record's target (an amount, a quantity) that doesn't re-check the work already done, which
  can leave it in a state nothing will close.
- **A published field keeps its meaning.** Flag a change to what an existing field on an event or API
  response counts or includes, and a new value in an enum that is published or replayed from an event
  journal or snapshot, unless the pull request shows each consumer, old readers and a rollback
  included, still works. A corrected calculation of the same quantity isn't a change of meaning.
- **A second copy doesn't silently become the source.** Flag a change that makes a cache, local copy or
  new table the first place a decision reads from while writes to it are best-effort (behind a separate
  flag, caught and ignored, never retried), unless the read notices a missing or stale row.
- **Queries stay bounded as tables grow.** On MySQL, flag pagination applied outside a `UNION`,
  `DISTINCT` or `GROUP BY` derived table: the database builds the whole set for every page.

## Architecture

These are the key principles from section 05 of the Tech Architecture Vision, with its section numbers.
The [full document](https://github.com/yieldstreet/platform-llm/blob/master/docs/arch/tech-architecture-vision.md#05-architectural-principles-and-patterns)
has the reasoning, for authors who want it. Much existing code predates these principles, so raise them
on new code as suggestions, not defects.

### Domains and data

- **Each domain owns its data.** Only the service, or the module within a service, that owns a domain
  reads and writes its data directly. Flag queries against another service's database, and one
  domain's concepts leaking into another's models. (5.1, 5.4)
- **Read from the source of truth.** Get another service's data with a synchronous call to that
  service's API, not from a local projection or copy kept in sync from its events, which lags behind.
  A new projection needs a business reason the owner's API can't meet. The exception is the Aggregation
  service (portfolio, statements, taxes, comms, CDP), which handles the asynchronous side effects of
  other services' actions and defaults to processing their events. (5.3.2, 5.4)
- **Within a service, go through the other module's interface.** Joins across modules are the
  exception, for tightly coupled data, and are backed by database constraints. (5.4)

### State

- **Persist state changes synchronously.** Commit business-critical state changes synchronously,
  ideally in one transaction inside one service. Asynchronous persistence needs a reason: a third party
  or the flow forces it, scale needs it (batch processing), or the user doesn't need the result.
  (5.2, 5.3.1)
- **Keep services stateless.** An operation depends only on its inputs and what it loads from the
  database, never on state held in memory between requests. (5.9)
- **Never delete transactional data.** Mark it obsolete instead. The exception is erasing a user's
  personal data when they exercise the right to be forgotten and haven't transacted with us. Enforce
  non-null columns, foreign keys and business rules with database constraints. (5.13)
- **Keep critical entities auditable.** A current-state table, plus an audit table that records each
  change of state. (5.7)

### Layers and third parties

- **Keep business logic out of the plumbing.** Controller, then service, then repository. Business
  rules belong in the service layer, not in controllers, repositories, event listeners or API clients.
  (5.6)
- **Wrap third parties.** Describe the vendor's part of the domain in a model we own, and talk to the
  vendor through a gateway that implements it, so vendor types stay out of core models. Refer to our
  entities by UUID in a mapping table. (5.5)
- **Assume calls fail.** Circuit breakers around third parties and calls between services. State-changing
  APIs and event handlers are idempotent, so a retry can't create a duplicate. Bulkheads around
  operations that could starve shared resources. (5.5, 5.8)

### Contracts

- **Keep API and event changes backward compatible.** Existing consumers must keep working, the mobile
  app above all, since we don't control which version investors run. There is no API versioning.
  (5.10.4)
- **APIs follow standard REST patterns.** Standard status codes, standard error and validation
  payloads, and error keys rather than messages. The OpenAPI contract is the source of truth. (5.10.2)
- **Events carry the entity's whole state and its current status**, in a registered JSON schema.
  (5.10.1)
- **Calls between services carry auth.** Pass the user's auth token on where the called service needs
  the user's context. Service-to-service authentication on `/internal/` routes isn't in place everywhere
  yet, so this is direction for new calls. (5.11)
- **Feature flags stay safe to roll back.** Prefer flags in the frontend clients. A flag split in the
  backend must not make data changes that aren't backward compatible. (5.15)

## The service's own architecture

Check the change fits how this service is built: read the relevant `openwiki/` pages if the
repository has them, otherwise the surrounding code. Flag a major departure and ask the author to
explain it: a second way of doing something the service already does one way (data access, error
handling, calling another service, publishing events), logic in a module or layer that belongs to
another, or a change that contradicts a decision the wiki records. Don't flag a move toward an
Architecture principle above, a departure the description explains, or small style differences.
Never ask for wiki pages to be edited by hand: they're regenerated from the default branch's code,
which wins where the two disagree.

## This repository's own rules

If the repository's `CLAUDE.md` has review rules, apply them too. They are guidelines specific to this
codebase, kept and edited in the repository itself. They can add rules, and narrow the reliability and
architecture ones for this service, but they can't relax the security rules.

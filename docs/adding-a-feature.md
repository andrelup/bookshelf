# Adding a Feature End to End

Adding a domain slice touches both stacks, and each stack already has a document that owns its
rules. This one owns what falls **between** them: the order the two halves have to be built in, the
contract where they meet, the authorization shape you have to choose before writing either, and the
traps that only appear when a change crosses a layer boundary.

Read it alongside exactly one or two of these, never all of them:

| For | Read |
|---|---|
| The backend order, layer by layer | [backend-hexagonal-architecture.md](./backend-hexagonal-architecture.md) §6 |
| ORM models, relationships, queries, optimistic locking, migrations | [backend-database-sqlalchemy.md](./backend-database-sqlalchemy.md) |
| The three backend test tiers, fixtures, fakes | [backend-testing.md](./backend-testing.md) |
| The frontend order, feature layout, routing, data access | [frontend-architecture.md](./frontend-architecture.md) §7 |
| The component catalogue, tokens, responsive rules | [frontend-ui-components.md](./frontend-ui-components.md) |
| Vitest and React Testing Library conventions | [frontend-testing.md](./frontend-testing.md) |

The decisions behind the shape of all this are ADRs in
[`docs/adr/`](./adr/README.md). Logging has no guide of its own yet: the rules are the "Logging"
section of `backend/CLAUDE.md` (structlog, never `print()`).

Examples below use the real BookShelf code wherever it exists: `Book` and `BookService` (a seller
owns a book), `FavouriteList` and `FavouriteListService` (a customer owns a list of books), and
`features/auth` as the frontend reference (the `wishlist` and `books` feature slots exist but are
not implemented yet). Where no real code illustrates a point, the example is a hypothetical
`Review` (a customer's review of a book) and is marked as such. Hypothetical examples name shapes,
not files — none of them exists in this repository.

---

## 0. Before you start

```bash
gh issue develop <n> --base develop --checkout   # one branch per issue, cut from develop
make db-up                                       # only PostgreSQL in Docker, detached
make dev-back                                    # backend on the host, port 8000
make dev-front                                   # frontend on the host, port 3000
```

(`make dev` brings the whole environment up in Docker Compose instead; for daily work the three
commands above are the usual route.)

Then decide two things, in this order, **before writing any code**. Both are cheap now and
expensive later:

1. **Which authorization shape the entity has** — §2. It determines the service's signature, the
   status codes the API can return, and which actions the UI is allowed to offer.
2. **What crosses the wire** — §3. It is the only thing both halves have to agree on, and the only
   thing that makes them buildable in parallel.

---

## 1. The order, and why the two halves meet in the middle

Each stack builds inside out, and each has its own ordered recipe:

- **Backend** — [backend-hexagonal-architecture.md](./backend-hexagonal-architecture.md) §6, the
  canonical thirteen steps: domain model → exceptions → port → service → ORM model → migration →
  repository → schemas → wiring → router → error mapping → `include_router` → tests.
- **Frontend** — [frontend-architecture.md](./frontend-architecture.md) §7: types → API module →
  context (only if stateful) → hooks → provider → components → `index.ts` → wiring into `app/`
  (page, route, navigation) → verification.

Neither recipe mentions the other, because the dependency between them is not an import — it is the
**API contract**. The frontend's types and API module are written against a response shape; until
that shape is settled, the frontend has nothing to be correct against.

That leaves two ways to sequence the work, and you have to pick one deliberately:

- **Sequentially** — finish and merge the backend, then write the frontend against the real
  endpoints. No risk of drift. This is the default.
- **In parallel** — freeze the contract in writing first, then build both halves against it. Worth
  it when the two halves are large enough to be separate branches. The cost of drift, if the backend
  ends up returning something else, is the frontend's types plus its test mocks — small, but real,
  so freeze the shape explicitly rather than assuming it.

### Who writes what

Within each half, implementation and tests are done by different agents, in this order:

1. The implementer (`fastapi-expert`, `react-expert`) builds the production code and never writes
   or edits a test file. It may run the suite. Its hand-off names the issue, what it built per
   acceptance criterion, the files it changed and the existing tests the change broke.
2. The test agent (`backend-tester`, `frontend-tester`) derives its cases from the issue's
   acceptance criteria first and reads the diff afterwards. It never edits production code. Tests
   that a legitimate change broke are its to update, or to report if the break is a regression.
3. A test that reveals a bug stays red, with no `skip`, no `xfail`, no `.skip`/`.todo`, and is
   reported with the expected and the obtained result. The implementer fixes the production code,
   never the test; if it thinks the test is wrong it says so and stops, and the test agent or the
   user decides.
4. The reviewer (`backend-reviewer`, `frontend-reviewer`) runs last, then the PR.

New tests go in their own commit, after the implementation commit, so the PR shows both steps.
Updates to existing tests that an issue-mandated change breaks travel in the implementation commit,
so that the existing suite stays green on every commit; the commit body says the test agent wrote
them. The last step of each recipe above, the tests, belongs to step 2 here.

### The trap the order creates

The inside-out order tempts you to wire the composition root before the adapter it points at
exists — the service and its port are written, the repository is not, and the unit tests only talk
to fakes anyway.

They will not run. `backend/tests/conftest.py` imports the FastAPI app (`from src.main import app`)
at module level for its HTTP client fixtures, that import pulls in `config/container.py`, and
pytest collects the root `conftest.py` for **any** subset of the suite. A provider pointing at a
module that does not exist yet therefore fails collection for the whole session — including every
unrelated suite that was green a minute ago.

The dependency rule orders what you **write**. It does not order what you can **run**. Either write
the repository before the wiring, or expect a red suite in between and do not go hunting for the
cause.

---

## 2. Choosing the authorization shape

Authorization lives in the domain service — never in the router, never in a FastAPI dependency, and
never only in the UI. The reasoning is Rule 4 of
[backend-hexagonal-architecture.md](./backend-hexagonal-architecture.md); what follows is the
choice that document leaves to you.

BookShelf has two roles, `UserRole.CUSTOMER` and `UserRole.SELLER` (`src/domain/models/user.py`),
and they are **not ranked**: neither includes the other. The role question is therefore an equality
check on `user.role`, written as a private helper on the service, because the rule is part of the
use case, not a shared utility. `User` carries the caller's `id`, which is what ownership is
compared against.

### Shape A — role only

The entity has no owner and every caller holding the role may act. One guard covers it. This is
what `BookService.create` does for a new listing, via `_ensure_seller`:

```python
@staticmethod
def _ensure_seller(user: User) -> int:
    """Check `user` has the "seller" role and return their (persisted) id."""
    if user.role != UserRole.SELLER:
        raise ForbiddenError("Only sellers can manage book listings")
    if user.id is None:
        # Defensive: an authenticated seller is always a persisted user.
        raise ForbiddenError("Only sellers can manage book listings")
    return user.id
```

The returned id is the owner the service stamps on the new row (see the create rule in §3).

### Shape B — role crossed with ownership

The entity records who created it, and the role alone is not enough: the caller must also be the
owner. This is the shape that **cannot** be expressed in the router: deciding it requires the
entity loaded, and by then you are already inside the use case. `BookService.update` and `delete`
do it with `_ensure_seller` followed by `_ensure_owner`:

```python
@staticmethod
def _ensure_owner(user: User, book: Book) -> None:
    if book.seller_id != user.id:
        raise ForbiddenError("Sellers can only manage their own books")
```

`FavouriteListService` is the same shape with one deliberate difference in what the failure
says: `_ensure_customer` guards the role, and `_get_owned_or_raise` answers **404** both for a
missing list and for a list another customer owns, so a customer probing ids cannot tell which
lists exist. Choose per entity whether a non-owner learns that the row exists (403, as for a book,
whose listing is public anyway) or not (404, as for a private list), and write the choice in the
service docstring.

The owner is taken from the authenticated user and **never** accepted from the request body —
`BookCreate` and `FavouriteListCreate` carry no `seller_id` / `owner_id`. A create schema that
carries one lets any writer publish as somebody else.

### Shape C — role pure, for an ownerless resource

Some entities belong to the system rather than to a user — a taxonomy, an editorial grouping, a
configuration set. There is no ownership to check, so there is no shape-B guard to write. Say so in
the service docstring rather than leaving a reader to wonder whether it was forgotten. No such
entity exists in BookShelf today; if a hypothetical `Category` table were added, the note would
read:

> Unlike `Book`, a `Category` has no owner — it belongs to the catalogue itself, not to a seller.
> Authorization is therefore role alone, and there is deliberately no `_ensure_owner` analogue.

### Shape D — authorize the parent, not the child

The interesting one, and the reason the other three are not enough. When a relationship joins an
owned entity to a governed one, *membership* is a different question from *the catalogue itself*:

- who may create or edit a `Book` — the governing role (a seller, and its owner), shapes A and B
- which books a given `FavouriteList` contains — whoever may edit **that list**, shape B

BookShelf resolves it by putting the membership endpoints on the **owned** side, as sub-resources of
the parent, authorized by the parent's rule:

```
POST   /favourite-lists/{list_id}/books              body: { book_id }
DELETE /favourite-lists/{list_id}/books/{book_id}
```

A customer can then collect any catalogue book in its own lists without being able to create or
edit one. Put the same endpoint under `/books/{id}/favourite-lists` and you have accidentally
handed the customer the book's permissions.

The ids in the body must be **resolved and validated by the service** before the repository sees
them — an unknown id is a 404 from the use case, not an integrity error from the database.
`FavouriteListService.add_book` does exactly this: it raises `BookNotFoundError` from
`BookRepository.find_by_id` before it touches the list.

### The ordering rule, which spans all four

**Check that the row exists before you check anything that depends on the row.**

```python
self._ensure_seller(seller)                      # role alone: needs no row
existing = await self._get_or_raise(book_id)     # 404 for everyone
self._ensure_owner(seller, existing)             # ownership: needs the row
```

Reverse the last two lines and a caller who does not own the row gets a 403 for a row that does not
exist, which tells them it does. A check on the caller's role alone depends on no row, so it leaks
nothing and may come first — both services do exactly that. Pick the order once and keep it
identical in every method of every service; a mixed order produces an API whose status codes leak
the contents of the database.

### The matrix is a test artefact, not just a design one

Write the permission matrix down — one row per role (and per owner / non-owner), one column per
operation — and turn every cell into a test. The API tier is where it belongs, because that is the
only tier that proves the rule survives the whole stack. See
[backend-testing.md](./backend-testing.md) §7.

---

## 3. The contract that crosses the wire

This section is the whole reason the two recipes can be followed independently.

### One schema per operation

Never one schema with everything optional. That shape is what quietly makes a version field optional
on update, and with it the optimistic lock becomes opt-in. Create, update, read and any sub-resource
payload are separate classes, and the differences between them are the contract. In
`adapters/inbound/schemas/`:

- **create** carries no `seller_id` / `owner_id` and no `version` (`BookCreate`,
  `FavouriteListCreate`)
- **update** carries a **mandatory** `version` — the lock enforced at the contract level, so a
  client that does not round-trip it cannot build a valid request (`FavouriteListUpdate.version` is
  `Field(ge=1)` with no default)
- **read** exposes `version`, so the client has something to round-trip (`BookResponse`,
  `FavouriteListResponse`)
- a **sub-resource payload** is its own class (`FavouriteListItemCreate`, carrying only `book_id`)

### A detail read gets its own response

When one endpoint needs more than the others — the related rows a detail screen shows, say — give
it **its own response schema** rather than widening the shared one. Hypothetically, if a book detail
screen needed its reviews:

```
GET  /books          -> BookListResponse        (the light shape: BookResponse rows)
GET  /books/{id}     -> BookDetailResponse      (BookResponse + its reviews)   # hypothetical
```

Widening the shared schema instead puts a field on every list row that only one screen reads, and
forces every existing caller and every existing test mock to grow it. Inheritance keeps the
duplication at zero.

### snake_case stops at exactly one file

The API speaks `snake_case` on the wire (`book_ids`, `owner_id`, and the `skip` / `limit` pair of a
list response). The SPA speaks `camelCase`. The translation happens in the feature's `api/` module
and nowhere else: a private `Raw*` interface mirroring the wire format, a pure mapper, and exported
functions that return domain types (`features/auth/api/` is the reference). That is also why
frontend tests mock the HTTP client with a **raw** payload — mocking an already-mapped object would
leave the mapper untested and a backend field rename would pass CI.

Details in [frontend-architecture.md](./frontend-architecture.md) §4.

### Freezing it

When both halves are built in parallel, write the contract down before either starts — the endpoint,
the exact response shape, and the field names on the wire. Two sentences in the issue are enough.
What is not enough is "the frontend will call the favourite lists endpoint".

---

## 4. Traps that only appear when a change crosses a layer

Each of these bit somebody. None of them belongs to a single layer's document, because each is
caused by two layers meeting.

**A 404 and a 500 are different screens, so the status code has to survive the trip.** The
data-access hook flattens a failure into a message; a detail screen needs to show "not found" for a
404 and "something broke" for everything else. `ApiError` already carries the HTTP `status`
(`frontend/src/types/api.ts`), but `useApi` currently keeps only `error.message` in its state. A
detail screen therefore needs the hook to expose the **status code** alongside the message, and the
screen branches on the number — never on the text of the error, which is server-authored copy that
will change. See [frontend-architecture.md](./frontend-architecture.md) §4.

**A path parameter on the frontend needs the matching route order on the backend.** The moment a
screen lives at `/books/:id`, the API has `GET /books/{book_id}` — and a parametrised path happily
swallows its literal siblings. That is why `GET /books/search` is declared *before*
`GET /books/{book_id}` in `book_router.py`: declared after, `search` would arrive as the path
parameter and fail its `int` coercion, surfacing as a 422 about a parameter the client never sent.
Specific routes before parametrised ones, always.

**The screen's own fetch and the session rehydration drain the same mock.** A screen that is gated
by a role *and* loads its own data has two independent callers hitting the mocked HTTP client:
`AuthProvider` rehydrating the user through `getCurrentUser()`, and the screen's own request. A
chain of one-shot mock resolutions (`mockResolvedValueOnce`) hands whichever resolves first the
wrong payload, non-deterministically. Key a single mock implementation on the requested path
instead, and assert gated content with the async queries. See
[frontend-testing.md](./frontend-testing.md) §4 and §5.

**Giving a component a router dependency breaks its siblings' tests.** The commit that wires a
listing to a new detail route gives that listing a `<Link>` — and every test file that rendered it
without a router now fails. There is deliberately no shared render helper
([frontend-testing.md](./frontend-testing.md) §6), so those files are updated by hand by
`frontend-tester`, in the implementation commit.

**A filter whose options have no endpoint ships a static list, marked as such.** If a select needs a
set of values and no route returns one, hard-code it with an inline comment saying it is a
placeholder. Book `category` is a free `String` column and no endpoint lists the existing
categories, so a category filter on the catalogue is exactly this case. That is a defensible
answer, not a documented one — the second screen that needs the same list is the signal to decide
properly.

---

## 5. Shapes beyond a plain entity

The rules for each of these live in
[backend-database-sqlalchemy.md](./backend-database-sqlalchemy.md); what follows is only which one
to reach for, and what it costs.

**A reference to another table — start with a bare foreign key.** A `ForeignKey` column does not
imply a `relationship()`. `BookORM.seller_id` is a bare `ForeignKey("users.id")` with no
relationship, and `BookService` resolves the seller by id. Add a `relationship()` only when you
actually navigate the association in a query; otherwise resolve by id, which keeps the two modules
independent of each other.

**One parent, many children (1:N).** The child table carries the foreign key. Whether the parent
gets a `relationship()` back is the same question as above — if the parent's use cases never read
its children, it does not need one. When it does, the eager-load and cascade rules are the ones in
the SQLAlchemy doc (`lazy="selectin"`, `cascade="all, delete-orphan"`, an explicit `order_by`), not
something to improvise per entity.

**Many to many.** BookShelf's only case is a favourite list and its books, modelled as a join
entity, `FavouriteListItemORM`: its own `id`, `list_id` and `book_id` foreign keys with
`ondelete="CASCADE"`, a named `UniqueConstraint("list_id", "book_id")`, and a `relationship()` only
on the owning side (`FavouriteListORM.items`). The domain never sees the join rows — `FavouriteList`
holds `book_ids: list[int]`. Reconciling the links on save is the delicate part — version bumps
(`attributes.flag_modified`) and the reconcile helper are written up in the SQLAlchemy doc, and
getting them wrong produces an entity whose version is wrong by exactly one, which reaches the next
caller as a spurious conflict.

**A closed set of values.** Never an `sa.Enum` column. Store a plain string with a length and
convert to the domain enum in the repository's mapper, the way the user role already does
(`UserORM.role` is a `String(20)`, converted to `UserRole`).

**Resolving an aggregate by something other than its id, self-reference, timestamps, soft delete.**
No code in this repository demonstrates any of these, so treat what follows as derivation rather
than precedent. A lookup by a natural key (a name, an email) is an extra repository method, and the
unique constraint on that key is what settles a race — the loser's `IntegrityError` is allowed
through to become a 409, not caught in the repository. A self-reference is an ordinary foreign key
back to the same table and follows the bare-FK rule above. Timestamp and soft-delete columns are
ordinary columns, but both leak into every query and every response schema, so decide them for the
whole project at once rather than per entity.

---

## 6. Checklist before opening the PR

- [ ] The domain imports nothing from `adapters`, `fastapi`, `sqlalchemy` or `pydantic`
      (`grep` from [backend-hexagonal-architecture.md](./backend-hexagonal-architecture.md) Rule 1
      prints nothing).
- [ ] The port declares only the methods the use cases call, and the repository does not inherit
      from it.
- [ ] Every new domain exception has its entry in `_STATUS_CODES`.
- [ ] Authorization lives in the service, the shape is one of the four in §2, and existence is
      checked before any check that depends on the row, in every method.
- [ ] The optimistic lock is armed end to end: the version column, the committed-value overwrite on
      update, and a link-only change that still advances the version exactly once.
- [ ] Specific routes are declared before parametrised ones.
- [ ] One schema per operation; `version` is required on update; the owner is never accepted on
      create.
- [ ] The migration was read, applied and downgraded once — or, if the table already existed,
      autogenerate was run and confirmed empty.
- [ ] Three tiers of backend test, the authorization matrix fully covered, coverage over 80 % in
      both stacks.
- [ ] The tests were written by the test agent from the issue's acceptance criteria, not by the
      agent that implemented the change; no test was skipped or weakened to get green.
- [ ] New tests are in their own commit after the implementation commit (updates to existing tests
      travel in the implementation commit), and the reviewer ran on the result.
- [ ] The feature is reachable only through its `index.ts`; the page is `lazy()` with a default
      export; the nav placeholder (`InactiveNavItem` in `Sidebar`, `DrawerItem` in
      `MobileAccountDrawer`) became a real link.
- [ ] No colour outside the tokens; no component used that is not in the `/componentes-ui`
      catalogue.
- [ ] `make lint` and `make test-back` pass. `make test-front` is still a placeholder, so run the
      frontend tests with `npm --prefix frontend run test`
      ([frontend-testing.md](./frontend-testing.md) §1). Conventional commit with a scope. PR
      against `develop` with `Closes #<n>`.

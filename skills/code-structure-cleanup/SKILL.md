---
name: code-structure-cleanup
description: For codebases built as a layered (n-tier) architecture with Domain-Driven Design conventions. Brings the backend layers (controllers, services, data access) and the frontend client into one consistent structure. Removes dead endpoints and everything behind them, gives each entity its own query class, each list filter its own class and each endpoint its own request and response shape with no eager or lazy loading of entities, applies one naming convention to every layer, and strips comments that good names make unnecessary. Use when asked to clean up, restructure or standardise a codebase.
---

# Code structure cleanup

This skill restructures an existing codebase without changing what it does. It was written from a real cleanup of a .NET
API with a React frontend, but the rules apply to any codebase with the same architecture.

## The architecture this skill is for

This skill is for a **layered (n-tier) architecture that follows Domain-Driven Design (DDD) conventions**. Each layer
calls only the one below it:

```
Frontend  ->  Controllers  ->  Services  ->  Queries (data access)  ->  Database
```

| Layer       | Its one job                                              | DDD term              |
|-------------|----------------------------------------------------------|-----------------------|
| Controllers | Receive a request and pass it to one service method      | Presentation          |
| Services    | Carry out a use case: check access, apply rules, save    | Application service   |
| Domain      | Hold the business rules that several services share      | Domain service        |
| Queries     | Read and write one entity                                | Repository            |

The DDD conventions the rules below rely on:

- **Entity**: something with its own identity, such as a client or a contact. It has an id and can be found, changed and
  deleted on its own.
- **Aggregate**: an entity together with the links it owns. A block owns its list of markets, so the block's class
  writes that list.
- **One repository per entity**: each entity has one class that reads and writes it. Part 3 applies this.
- **Specification**: the conditions that select a set of records are named and kept in one place. Part 4 applies this
  to list filters.
- **Ubiquitous language**: the code uses the words the business uses. Part 6 applies this.

If your codebase is organised differently, for example as vertical slices or as an event-sourced system, Parts 1, 2 and
7 still apply, but Parts 3 to 6 assume these layers.

The cleanup has seven parts. Do them in this order, because each one makes the next smaller:

1. Remove modifiers that do nothing
2. Remove unused endpoints and everything behind them
3. Give each entity its own query class
4. Give each list filter its own home
5. Give each endpoint its own request and response shape
6. Apply one naming convention to every layer
7. Remove unnecessary comments

Every part ends the same way: build, run the tests, and start the application. Never move to the next part on a broken
build.

## Before you start

- **Work on a branch**, and commit after each part so that a part can be reviewed or reverted on its own.
- **Find the generated code** (API clients, ORM migrations, third-party SDK wrappers) and exclude it. Regenerate it;
  never edit it.
- **Find what holds names as text**: route tables, authorization allow-lists, tests that assert on method names,
  dependency-injection registration lists, documentation. A rename that misses these compiles and then fails at start-up
  or in a test.
- **Confirm the application starts and the tests pass** before changing anything, so that a later failure is known to be
  yours.

## Part 1: Remove modifiers that do nothing

A `virtual` method that nothing overrides is noise. It usually survives from a framework that needed it for proxies.

A modifier is safe to remove when all of these hold:

- No class inherits from the class and overrides the member.
- No proxy, interception or mocking library is referenced by any project.
- The web framework does not require it (routing and model binding do not).

Keep the modifier on any member that is actually overridden.

## Part 2: Remove unused endpoints, and what is behind them

### Find the unused endpoints

An endpoint is unused when nothing in the frontend calls it. Check both ways a frontend reaches an endpoint:

- a call on the generated client, such as `clientController.getList(...)`
- a URL written as text, such as `'api/Client/Export'` for a file download

Searching only for the first will report every download and export as unused.

### Sort them before deleting

Not everything without a caller is dead. Put each unused endpoint in one of two groups:

| Group                            | Examples                                                                 | Action              |
|----------------------------------|--------------------------------------------------------------------------|---------------------|
| Leftover plumbing                | single-record reads no screen uses, old lookups, superseded endpoints    | Remove              |
| A working feature with no screen | an import with a template, a conversion that the documentation describes | Ask the owner first |

Deleting the second group removes a capability, so it is the owner's decision. Present the list and wait.

### Follow each removal down the layers

Removing a controller action often leaves a service method with no caller, which leaves a query with no caller, which
leaves a model with no reference. Follow the chain until nothing more is unused:

1. Remove the controller action.
2. For each method that action called, remove it and build. If the build fails because something else still calls it,
   put it back.
3. Repeat for the methods those methods called, and so on, until a pass removes nothing.
4. Delete the request and response models that are no longer referenced.
5. Delete controllers and services that have no members left, and remove them from any registration list.

Let the compiler decide what is unused. A text search cannot tell `ClientService.Get` from `ProductService.Get`.

### Then clean up what the removal exposed

- Private fields and constructor parameters that only the removed code used.
- Private helper methods and nested types with no remaining caller.
- Marker interfaces whose only purpose was to tie the removed methods together.
- Entries for the removed actions in route tables and authorization allow-lists.
- Translation or message texts that only the removed code used.
- Documentation that describes a removed capability.

### Remove what a previous framework or template left behind

A project that was started from a template, or that moved off a framework, usually still carries what the template or
framework put there. None of it is called by an endpoint, so the steps above do not find it. Look for:

- **Files nobody runs**: deploy scripts for a database the project does not use, sample images, package manifests for
  a theme that was removed.
- **Configuration sections no code reads.** Search the code for each top-level key in the settings file.
- **Services that are implemented and registered but never received by anything.** These are the hardest to see. A
  text search finds the interface in three places (its declaration, its implementation and its registration), and the
  compiler is satisfied, so it looks used. Ask a different question: which constructor takes it? If none does, remove
  the interface, the implementation and the registration together.
- **Marker interfaces and base classes** that exist only because the old framework required them.
- **Names that still carry the old framework's name**, in identifiers and in leftover notes.

Keep what is in use, whatever its origin. A paging class that every list returns is the project's own code now, even
if its name came from the old framework. Renaming it is a separate decision for the owner, because it touches every
caller.

Two things go wrong when deleting unreferenced classes in bulk:

- A class of extension methods is never named by its callers, so a search for the class name finds nothing while its
  methods are used everywhere. Exclude extension classes from the search and let the build decide.
- Removing the last type in a namespace breaks every file that still imports that namespace. Remove those import
  lines in the same step.

Finally, delete the generated frontend client and regenerate it from scratch. Regenerating in place can leave stale
files for endpoints that no longer exist.

## Part 3: One query class per entity

### The rule

- **Each entity has its own query class**, named for its table: `ClientQueries`, `ContactQueries`, `UserQueries`.
- **A write to an entity lives in that entity's class.** Deleting a contact is `Contacts.DeleteContact`, even when the
  caller is working on a client.
- **A link table has no class of its own.** The entity that owns the link writes it: `Blocks.AddBlockMarket`.
- **Reads that cross several entities** live in a class named for the job: `Lookups`, `Dashboard`, `Reporting`.

"Entity" here means something with its own identity: it has an id, and it can be found, updated and deleted on its own.
A table that only joins two others is a link, not an entity.

### How to apply it

1. List every query class and the tables each one writes. A class that writes more than one table is a candidate.
2. For each extra table, decide whether it is an entity or a link. Create a class for each entity and move its methods
   there. Leave links with their owner.
3. Rename any class that is not named for its table (`AccountQueries` holding users becomes `UserQueries`), together
   with the accessor that reaches it.
4. Update every call site and build.

Move the method bodies unchanged. A structural change and a behaviour change in the same commit cannot be reviewed.

## Part 4: Give each list filter its own home

A list screen lets the user narrow what they see: by text, by status, by a date range, by a parent record. Written
inline, those conditions bury the query. A method that should read "take the table, filter it, page it" becomes thirty
lines of `if` statements, and the same conditions get copied into the export and the count.

### The rule

- **Each list filter is one class in the data layer**, holding the values the user chose and one method that applies
  them to a query: `ClientFilter.ApplyFilter(query)`.
- **The query method calls it in one line** and keeps only what is not the user's choice: the table, the joins, the
  columns returned and the ordering.
- **The filter class is not the API request.** The request class is what the browser sends; the service copies its
  values into the filter. A request class that contains database conditions ties the public API to the table layout and
  lets the presentation layer reach past the service.
- **Access rules are a separate step, applied first.** What the caller is allowed to see is not a filter the caller
  chose. Keep it in its own named place and never let a value from the request decide it.

```csharp
// Before
var q = schema.Clients.From().Where(c => !c.IsDeleted);
if (filter.IsActive is { } active) q = q.Where(c => c.IsActive == active);
if (Normalise(filter.Term) is { } t) q = q.Where(c => c.Name.ToLower().Contains(t) || c.Email.ToLower().Contains(t));
if (filter.PriceListId is { } id) q = q.WhereExists(schema.PriceListClients, (c, pc) => pc.ClientId == c.Id && pc.PriceListId == id);
return q.Select(...);
```

```csharp
// After, in the query class
var q = ClientVisibility.Within(schema.Clients.From().Where(c => !c.IsDeleted), filter.Scope);
q = filter.ApplyFilter(q, schema);
return q.Select(...);
```

```csharp
// After, in ClientFilter
internal ISelectQuery<Client> ApplyFilter(ISelectQuery<Client> query, Schema schema)
{
    query = query
        .WhereEqual(IsActive, c => c.IsActive)
        .WhereTextContains(Term, c => c.Name, c => c.Email);

    if (PriceListId is { } id)
        query = query.WhereExists(schema.PriceListClients, (c, pc) => pc.ClientId == c.Id && pc.PriceListId == id);

    return query;
}
```

### Small helpers for the common conditions

Most conditions have the same shape: "if the user gave a value, compare this column to it". Write a helper for each
shape once, so a condition is one line:

| Helper                               | Meaning                                                    |
|--------------------------------------|------------------------------------------------------------|
| `WhereEqual(value, column)`          | if a value was given, the column equals it                 |
| `WhereAtLeast(value, column)`        | if a minimum was given, the column is at least that        |
| `WhereAtMost(value, column)`         | if a maximum was given, the column is at most that         |
| `WhereTextContains(term, columns…)`  | if text was given, any of the columns contains it          |
| `WhereTextEquals(text, column)`      | if text was given, the column equals it, ignoring case     |

A condition that does not fit a helper, such as one that needs a sub-query, is written out in full inside the same
`ApplyFilter` method. Do not invent a helper for a shape that appears once.

### Make the helpers conform to the data-access library

A helper builds a condition and hands it to the library, so it has to produce exactly what the library can translate
to SQL. Before writing any:

- **Use the library's own query and condition types.** A helper written for `IQueryable` does not work on a library with
  its own query type, and the reverse.
- **Build the condition in the shape the compiler would have produced.** Libraries translate the expression a hand-written
  lambda compiles to. A helper that builds the same comparison a different way may compile and then fail, or be
  translated differently, at run time.
- **Pass in anything a sub-query needs.** If the library keeps its tables on a schema object, the filter method takes
  that object as a parameter.
- **Prove it on one filter before applying it to the rest.** Convert one list, run it with a text value and a yes/no
  value, and compare the rows returned with the old code.

### Where a query joins tables

A condition on a joined table can only be applied after the join. Give the filter one method per stage, each named the
same and told apart by the query type it takes:

```csharp
query = filter.ApplyFilter(query);     // conditions on the main table
var joined = query.InnerJoin(...);
joined = filter.ApplyFilter(joined);   // conditions on the joined tables
```

Keep both methods in the same filter class, so everything the user can narrow by is in one file.

### Check that nothing changed

This part moves conditions without changing them, so the proof is that every list returns the same rows as before:

1. Before the change, call every list endpoint once with no filter and once per filter field, and record each response.
2. Make the change.
3. Call the same requests again and compare. Any difference is a condition that was moved wrongly.

Vary the values: a text that matches, a text that matches nothing, both values of a yes/no, a few ids. A filter that
is only ever tested with a value that matches nothing proves nothing.

## Part 5: Give each endpoint its own request and response shape

An endpoint should fetch exactly the data it returns, and return exactly the data its screen uses. Two habits work
against that: loading whole entities with their related records, and reusing one large class for many endpoints.

### Do not load related entities; select what the endpoint needs

Object-relational mappers offer two shortcuts for reaching related data:

- **Eager loading**: `.Include(u => u.Department)` tells the query to bring the whole related entity along.
- **Lazy loading**: touching `user.Department` later quietly runs another query to fetch it.

Both hand the caller entities, and both cause problems:

- **Too much data.** `.Include` loads every column of every included table when the screen needs three of them.
- **Hidden queries.** With lazy loading, a loop over 50 rows that reads one related field runs 51 queries, and nothing
  in the code shows it.
- **The table layout leaks out.** Whatever receives an entity can reach any column and any relation, so a table change
  can break a screen nobody knew depended on it.
- **Accidental exposure.** Returning an entity returns all of it, including columns such as a password hash that were
  never meant to leave the server.

Instead, the query selects straight into a class shaped for the endpoint. Only the named columns are read, in one
query, and what comes back has no path to anything else:

```csharp
// Before: loads every column of the user, the department and the subscriber
var user = db.Users
    .Include(u => u.Department)
    .ThenInclude(d => d.Subscriber)
    .Single(u => u.Id == id);
return user;
```

```csharp
// After: reads four columns in one query
return db.Users
    .Where(u => u.Id == id)
    .Select(u => new UserDetailResponse
    {
        Id = u.Id,
        FullName = u.FirstName + " " + u.Surname,
        DepartmentName = u.Department.Name,
        SubscriberName = u.Department.Subscriber.Name,
    })
    .Single();
```

The rule: **no `.Include`, no lazy loading, and no entity ever leaves the server.** A query that feeds a screen
returns a class of plain values, and no API request or response is a database entity.

A service may still load one entity by its key in order to check a rule or change it and save it. That entity stays
inside the service; what the endpoint sends back is built from it, field by field.

### One request class and one response class per endpoint

Each endpoint has a class for what it receives and a class for what it returns, named for the endpoint:

| Endpoint          | Receives               | Returns                |
|-------------------|------------------------|------------------------|
| `GetClientById`   | the id                 | `ClientDetailResponse` |
| `GetAllClients`   | `GetClientsRequest`    | a page of `ClientListItem` |
| `AddClient`       | `AddClientRequest`     | the new id             |
| `UpdateClient`    | `UpdateClientRequest`  | nothing                |

- **Reuse a class only when another endpoint needs exactly the same fields.** If it needs one field more or one field
  fewer, it is a different shape and gets its own class.
- **If no existing class fits, create one.** A new small class is cheaper than a shared one that half its callers fill
  with nulls.
- **Do not reuse the detail class for the list.** A list row usually needs five fields and the detail screen twenty.
  Returning the detail class from the list reads fifteen unused columns for every row.
- **Do not reuse the response class as the request.** What the server sends back includes things the caller must not
  set, such as ids, audit fields and computed totals.
- **Do not use the database entity as either.** That is the leak described above, in both directions: it exposes every
  column on the way out and lets a caller set any column on the way in.

### Nested wrappers in list responses

A common leftover from generated code is a list whose rows are "the entity plus its related objects":

```json
{
  "farm":    { "id": 12, "name": "Hillside", "totalHectares": 85 },
  "client":  { "id": 4, "name": "Hillside Farming", "tradingName": null, "accountCode": null,
               "phone": null, "email": null, "isActive": false },
  "contact": { "id": 9, "name": "Peter", "surname": "Nel", "position": null, "email": null, "cell": null }
}
```

The screen shows the client's name and the contact's name. The response carries a whole client and a whole contact,
with two or three fields filled in and the rest sent empty. This can happen even when the query behind it is lean: the
query reads five columns, and the service then places them into large nested classes.

It is wasteful, and it is misleading. `row.client.email` exists, compiles and is always empty, even for a client that
has an e-mail address.

Give the list its own flat row class, named for what it is (`FarmListItem`), with related names as plain values:

```json
{
  "id": 12, "name": "Hillside", "totalHectares": 85,
  "clientId": 4, "clientName": "Hillside Farming",
  "contactId": 9, "contactName": "Peter", "contactSurname": "Nel"
}
```

**How to find them.** Call each list endpoint and count, per row, how many of the returned values are empty (null,
blank, zero or false). Some of those are real data, so read the number as a signal, not a measurement. A list where
most of each row is empty is returning a shape that was not designed for it.

**What to keep.** A nested object or array is fine when the screen uses all of it, such as a row's list of tags. The
problem is a nested object that is mostly empty.

**What it changes.** Every screen that reads the list has to read the new field names, so do one list first and agree
the shape before doing the rest. The single-record endpoint can keep a richer class; only the list needs to be flat.

**How to check it.** The response bodies differ by design, so they cannot be compared directly. Instead, run the old
and the new code side by side against the same database, send both the same requests, and compare the total count and
the ordered list of row ids. The rows must match exactly; only their shape may differ.

### How to apply it

1. Search the data layer for `.Include`, `.ThenInclude` and any lazy-loading setting, and for methods whose return type
   is an entity.
2. For each one, find the endpoint it serves and list the fields that endpoint's screen actually uses.
3. Find a class with exactly those fields, or create one, and change the query to select into it.
4. Remove the `.Include`. If the build breaks because a caller was reaching into a related entity, that field belongs
   in the class.
5. Do the same from the other side: for each endpoint, check whether its request and response classes are shared with
   an endpoint that needs different fields, and split them where they are.

Then run the check from Part 4: record each endpoint's response before the change and compare it after. The fields the
screen uses must be unchanged; fields the screen never used should be gone.

## Part 6: One naming convention

### Why names matter

Naming is where clean code starts. You name things hundreds of times a day, and code is read far more often than it is
written. Here is a simple test for a good name: someone reading it should understand what the thing is or does without
looking at how it works.

Start with a before-and-after so you can feel the difference. The examples in this section are in Python, but the rules
apply in any language.

```python
# Before
def proc(d, t):
    r = []
    for x in d:
        if x[2] > t and x[3]:
            r.append(x)
    return r
```

```python
# After
def find_large_active_blocks(blocks, min_hectares):
    large_active_blocks = []
    for block in blocks:
        if block.hectares > min_hectares and block.is_active:
            large_active_blocks.append(block)
    return large_active_blocks
```

Both do exactly the same thing. To understand the first one, you have to run it in your head and guess what `x[2]`
means. The second one reads almost like a sentence. That difference, multiplied across a whole codebase, is what clean
code is about.

### The rules of a good name

**1. Reveal intent.** A name should answer why the thing exists and what it holds.

```python
d = 42                          # 42 what?
days_since_last_census = 42     # obvious
```

**2. Different kinds of things get different shapes of names.** This one habit makes code much easier to scan:

```python
class CensusReport:              # classes: nouns
blocks = [...]                   # collections: plural
block = blocks[0]                # single items: singular
is_irrigated = True              # booleans: questions (is_, has_, can_, should_)
has_census_data = False
def calculate_total_hectares():  # functions: verbs
```

A boolean called `irrigation` is ambiguous: is it a flag, an object, or a schedule? `is_irrigated` can only mean one
thing.

**3. Don't lie.** A misleading name is worse than a vague one, because the reader trusts it.

```python
block_list = {100: block_a, 101: block_b}   # it's a dict, not a list

def is_valid(block):
    ...
    db.save(block)    # a "check" function that secretly saves
```

The reader assumes `is_valid()` is safe to call anywhere, and now it is writing to the database. That kind of name
causes real bugs.

**4. Replace magic numbers with named constants.**

```python
trees = hectares * 1450                      # why 1450?

TREES_PER_HECTARE_HIGH_DENSITY = 1450
trees = hectares * TREES_PER_HECTARE_HIGH_DENSITY
```

Now the number explains itself. It is also searchable, and if it ever changes, you change it in one place.

**5. Pick one word per concept and stick to it.** If one function is `get_farms()`, another is `fetch_blocks()`, and a
third is `retrieve_clients()`, the reader will wonder whether they behave differently. Choose one verb, like `get_`, and
use it everywhere.

**6. Avoid noise words.** `block_data`, `block_info`, `BlockManager` and `BlockHelper` usually say nothing that `block`
or a more specific name would not. Ask yourself what a "manager" actually does. If it schedules census runs, call it
`CensusScheduler`.

**7. Name length should match scope.** Short names are fine when the scope is tiny. Wide scope needs descriptive names.

```python
for i in range(3):        # fine: lives for one line
    ...

i = load_config()         # bad: used across 200 lines
```

**8. Use the domain's language.** If farmers say "block" and "cultivar", the code should too, not `area_item` and
`fruit_type`. When the code matches how users talk, you can discuss bugs with them directly, and new developers learn
the business by reading the code. This is the DDD idea of ubiquitous language.

### When a name is hard to find

When something is hard to name, the name usually is not the problem. The design is. If the only honest name for a
function is `validate_block_and_save_and_email_owner()`, the function is doing three jobs and should be split into three
functions. Struggling to name something is an early warning sign, so treat it as a signal and look at the design.

Renaming is also cheap. An IDE can rename a symbol safely across the whole project. If you find a better name a week
later, change it.

### Method names in a layered codebase

The rules above apply everywhere. These are the specific forms this skill applies to methods in every layer:

| Rule                                   | Write                                         | Not                            |
|----------------------------------------|-----------------------------------------------|--------------------------------|
| A name is a verb plus what it acts on  | `GetClientById`, `AddClient`, `DeleteContact` | `Find`, `Add`, `Delete`        |
| Reads start with `Get`                 | `GetAllClients`, `GetContactsForClient`       | `Clients`, `ContactsForClient` |
| A yes/no question reads as one         | `ClientNameExists`, `IsCropInactive`          | `CheckClientName`              |
| No `Async` suffix                      | `GetClientById`                               | `GetClientByIdAsync`           |
| No name ends in a dangling preposition | `DeleteNotes(parentId)`                       | `DeleteNotesFor(parentId)`     |

The entity stays in the name even when the class already names it. `Clients.GetClientById` repeats a word, and that is
deliberate: a developer who searches the codebase for "GetClient" finds it, and a search for "Get" or "Find" finds
nothing useful.

### When a rule has an exception

- **A framework names the member.** Members that a framework calls by name, or that implement a framework interface,
  keep the name the framework expects, `Async` included.
- **A synchronous twin exists.** If `Transaction` and `TransactionAsync` both exist, the suffix is what tells them
  apart.
- **Two names would collide.** Keep a qualifier only where dropping it would leave two methods with the same name in one
  class: `DeleteItemsForOrder` and `DeleteItemsForCustomer`.
- **The preposition is part of the verb.** `CopyTo`, `AppliesTo` and `WorksOn` are complete.

### The suffix removal changes the API

If routes are built from method names, removing `Async` from controller actions changes every URL, and the generated
frontend client follows. Plan for it:

- Regenerate the client and update every call site in the frontend.
- Update URLs written as text: downloads, exports, the login call, anything not generated.
- Deploy the API and the frontend together. A browser tab running the old frontend will get "not found" on every call
  until it is refreshed.

### Controller layout

- One controller per service, each action passing straight through to one service method.
- Attributes first, then the signature, then the body, with one blank line between actions.
- One indentation style across all controllers.
- No commented-out actions.

## Part 7: Remove comments

A codebase that needs many comments usually has names that are not doing their job. After Part 6 the names should carry
the meaning, so most comments can go.

**Remove:**

- documentation blocks on classes, methods and properties (`<summary>`, JSDoc)
- comments that restate what the code does
- comments that explain a business concept the names already express
- section dividers
- commented-out code

**Keep, as exactly one line:**

- a limitation of a library or framework that forces the code to look the way it does
- a rule that looks wrong but is right
- a reason an entry is on an allow-list
- whatever a linter requires, such as a note in an intentionally empty `catch` block

When a kept comment is longer than one line, rewrite it as one line. If it cannot be said in one line, the explanation
belongs in the project documentation.

Remove only whole-line comments. Text that looks like a comment inside a string, such as a URL or a template, is code.

## Checking the work

Run this after every part:

1. **Build** every project, including tests.
2. **Run the tests.**
3. **Regenerate the frontend client**, then run the frontend's type check, linter and build.
4. **Start the application.** Start-up checks, such as a route or authorization audit, only run here.
5. **Call the API for real**: sign in, read a list and read one record through several controllers. A build proves the
   names match; only a request proves the routes do.

A passing build is not enough on its own. Renames that go through text can leave a call that compiles against a
different method than before.

## Things that go wrong

These are the mistakes this cleanup actually ran into.

| What happened                                                                                                                          | How to avoid it                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| A method reached through a local variable (`var q = db.Clients; q.Find(...)`) was missed by a rename that matched on `db.Clients.Find` | Build after every rename and fix what the compiler reports                   |
| A rename broke a class that implements a framework interface                                                                           | List framework-named members before renaming, and exclude them               |
| A test asserted on method names held as text                                                                                           | Search tests for the old names as quoted strings                             |
| A start-up audit failed on entries for actions that no longer existed                                                                  | Re-key or remove allow-list entries with the actions                         |
| A renamed method collided with a field or property of the same name                                                                    | Check the new name against every member of the class, not only methods       |
| A rule that keeps names starting with a verb treated `Address` as starting with `Add`                                                  | Match verbs on a word boundary: the next letter must be a capital            |
| Removing the only comment from a `catch` block failed the linter                                                                       | Leave a one-line reason in intentionally empty blocks                        |
| The first naming convention was rejected after it had been applied everywhere                                                          | Agree the convention on three or four example names before renaming anything |
| A list endpoint reused the detail class and read every column for every row                                                            | Give the list its own small class with only the columns it shows             |
| A service was deleted as unreferenced although its methods were used, because it only held extension methods                           | Exclude extension classes from name-based searches; let the build decide     |
| A filter helper was written for the wrong condition type and did not compile against the data-access library                           | Check the library's own query and condition types before writing helpers     |

## Decisions to take to the owner

Stop and ask before doing any of these. Each one is a preference or a loss of capability, and neither can be read from
the code.

- Removing a working feature that has no screen.
- The naming convention itself. Show a short before-and-after table and get agreement first.
- How far to split the data layer: one class per entity, or one per table including links.
- Whether list filters live on their own class in the data layer or stay inline.
- Removing a field from a response because no screen uses it, when other systems may call the API.
- Renaming classes that came from an old framework but are still in use everywhere.
- Whether to change public API routes, and when the change can be deployed.
- Which comments are worth keeping, if the owner wants to review the shortlist.

## Report at the end

Tell the owner, in plain terms:

- what was removed, with counts per layer
- what was renamed, with a few before-and-after examples
- what was deliberately left alone, and why
- what was checked (build, tests, start-up, real requests) and what was not
- anything that must happen at deployment, such as releasing the API and frontend together

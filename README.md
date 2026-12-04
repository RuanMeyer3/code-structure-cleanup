# code-structure-cleanup

A [Claude Code](https://claude.com/claude-code) skill that restructures an existing codebase without changing what it does.

It is for projects built as a **layered (n-tier) architecture with Domain-Driven Design conventions**, where each layer calls only the one below it:

```
Frontend  ->  Controllers  ->  Services  ->  Queries (data access)  ->  Database
```

## What it does

The cleanup has seven parts, done in order because each one makes the next smaller:

| # | Part | Result |
|---|---|---|
| 1 | Remove modifiers that do nothing | No `virtual` on members nothing overrides |
| 2 | Remove unused endpoints | Endpoints no screen calls are gone, with the service methods, queries and models only they used |
| 3 | One query class per entity | `ClientQueries`, `ContactQueries`, `UserQueries`; a write to an entity lives in that entity's class |
| 4 | Give each list filter its own home | Filter conditions move out of the query method into a filter class |
| 5 | Give each endpoint its own request and response shape | Flat, purpose-built models; no entity leaves the server, no eager or lazy loading |
| 6 | One naming convention | Verb plus entity in every layer: `GetClientById`, `GetAllClients`, `AddClient` |
| 7 | Remove unnecessary comments | A better name replaces the comment; a real reason gets one line |

After every part Claude builds, runs the tests, starts the application and calls the API for real before moving on.

## What to expect

- **It asks before it decides for you.** The naming convention, removing a working feature that has no screen, and changing public routes are your decisions. Claude shows a short before-and-after and waits.
- **Behaviour stays the same.** Method bodies are moved unchanged; structure and behaviour are never changed in the same step.
- **It reports at the end**: what was removed, what was renamed, what was left alone and why, and what was and was not checked.

## Is it right for your project?

The skill was written from a real cleanup of a .NET API with a React frontend. The rules are not tied to that stack, but the examples use C# and TypeScript.

| Your codebase | What applies |
|---|---|
| Layered, with controllers, services and a data-access layer | All seven parts |
| Organised differently (vertical slices, event sourcing) | Parts 1, 2 and 7 |

It is a large change. Use it on a branch, on a project with a build that passes and tests you trust.

## Install

Copy the skill folder into your Claude skills directory.

**For every project on your machine:**

```bash
git clone https://github.com/RuanMeyer3/code-structure-cleanup.git
mkdir -p ~/.claude/skills
cp -r code-structure-cleanup/skills/code-structure-cleanup ~/.claude/skills/
```

**For one project, shared with your team:**

```bash
mkdir -p .claude/skills
cp -r /path/to/code-structure-cleanup/skills/code-structure-cleanup .claude/skills/
```

Start a new Claude Code session afterwards so the skill is picked up.

## Use

Ask Claude in plain words:

```
Clean up the structure of this codebase.
```

or run it by name:

```
/code-structure-cleanup
```

You can also ask for one part only, for example "remove the unused endpoints and everything behind them".

## Contributing

Issues and pull requests are welcome, especially mistakes the skill should warn about and examples from other stacks.

## License

[MIT](LICENSE)

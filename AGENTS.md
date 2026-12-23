# Instructions for coding agents

Morocco's public open data as a documented, versioned API: TypeScript, Fastify, Node.js 22 or newer. This repository
is a fork of [MoroccoAPI/MoroccoAPI](https://github.com/MoroccoAPI/MoroccoAPI).

Read the principles and the data licensing section in [`README.md`](README.md), then
[`CONTRIBUTING.md`](CONTRIBUTING.md). They come first when something here is unclear.

## Check every change

```bash
npm install
npm run check
```

It runs the type check, the tests, the build and the dependency audit. `npm run dev` serves the site on
`http://127.0.0.1:3000` and the API documentation on `/docs`.

## Where things are

- `src/<domain>/`: one folder per subject, with its routes, schemas, types and metadata.
- `data/<domain>/`: the records the API serves.
- `sources/<domain>/`: where each dataset comes from, its licence, dates and checksums.
- `test/<domain>/`: tests for the API and the data.
- `src/docs/`, `src/home/`, `src/web/`: the documentation, the homepage and their shared theme.

## Rules

- No record without a source. Add or update the file in `sources/` in the same change as the data.
- Check the licence before you write code. If reuse is not clearly allowed, stop and say so.
- Never invent, estimate or fill in a value. Leave it out, or mark it missing the way the domain already does.
- No personal data: no identity number, phone owner, home address or citizen profile, in code, data or tests.
- A breaking change to a response needs a new API version. Do not change an existing one.
- Keep the Arabic, French and English names from the source. Do not translate a name yourself and present it as official.

## Git

- Use Conventional Commits.
- Open pull requests on this fork. The GitHub CLI can pick the upstream project by default, so name the repository
  with `gh pr create --repo exceev-technology/morocco-api`. Propose a change upstream only when a maintainer asks.

## Pages

After a change to the homepage or the documentation, open it in a browser at phone and desktop width, with Arabic text
in view where the page has some. Fix what looks wrong and look again.

# my-website-cms

The Sanity Studio for [zachscroggins.com](https://zachscroggins.com). It holds the content for the site: blog posts, portfolio articles, tags, companies and roles.

The site lives in a separate repo, [`ZachScroggins/my-website`](https://github.com/ZachScroggins/my-website). It reads this content with GROQ through `next-sanity`.

- Studio: https://my-website-cms.sanity.studio

## Stack

- Sanity Studio 6, React 19, TypeScript
- `@sanity/code-input` for code blocks in posts
- Presentation Tool for live preview and click-to-edit
- A Sanity Function that tells the site to revalidate when content changes

## Getting started

```bash
npm install
npm run dev
```

The Studio runs at http://localhost:3333. Its Presentation Tool previews the site at http://localhost:3000, so start the site's dev server too. In production it previews https://zachscroggins.com (set in `.env.production`).

## Scripts

| Command           | What it does                                                                                         |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| `npm run dev`     | Run the Studio locally                                                                               |
| `npm run build`   | Build the Studio                                                                                     |
| `npm run deploy`  | Deploy the Studio by hand                                                                            |
| `npm run typegen` | Extract `schema.json` and write types for the site's GROQ queries to `../my-website/sanity/types.ts` |

## Content model

Schemas are in `schemaTypes/documents/`.

| Type      | What it is                                                                                                                             |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `post`    | Blog post. `kind` is `post` or `portfolio-article`. Portfolio articles also have an `accomplishment`, the line shown on the home page. |
| `tag`     | A technology or topic with its own page at `/tags/<slug>`. Has a description, links, an SVG icon and a logo.                           |
| `company` | A company, with an ordered list of `roles`.                                                                                            |
| `role`    | A job title, with an ordered list of portfolio articles as `accomplishments`.                                                          |

The home page Portfolio section is built from `company → roles → accomplishments`.

## Changing the schema

1. Edit `schemaTypes/`, then run `npx tsc --noEmit`.
2. Run `npm run typegen`.
3. Run `npx sanity schema deploy` so the Sanity MCP server and other tools see the new schema.
4. Update the queries and components in the site repo.

Don't delete a field that has data. Deprecate it first.

## Revalidation function

`functions/invalidate-tags/` (declared in `sanity.blueprint.ts`) is a sync tag invalidate function. When published content changes, it POSTs the stale tags to `https://zachscroggins.com/api/revalidate-tags`, then calls `done` so open pages refresh.

```bash
npx sanity@latest blueprints plan
npx sanity@latest blueprints deploy
npx sanity@latest functions logs invalidate-tags
```

`SANITY_REVALIDATE_SECRET` is a function env var and must match the site's Vercel env var.

## Deploying

Merging to `main` deploys the Studio through `.github/workflows/deploy-studio.yml`. Changes to markdown, `functions/` and `sanity.blueprint.ts` don't trigger it.

## Conventions

- Work on a feature branch and open a PR.
- Let Sanity generate `_id` values and link documents with references.
- Agent notes are in [`AGENTS.md`](AGENTS.md).

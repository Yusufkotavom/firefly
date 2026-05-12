# Universal Blog + Marketing Blog Readiness Plan

## Goal

Prepare Firefly to support:

- Universal blog content
- Marketing blog content
- Shared content taxonomy via `project` and `service`
- Sanity as the source of truth for content
- GitHub + Vercel deployment workflow

## 1) Current baseline

- Firefly currently uses local markdown collections (`src/content/posts`, `src/content/spec`).
- Content schema is in `src/content.config.ts`.
- Vercel deployment config already exists (`vercel.json`).

## 2) Schema updates completed in this repo

- Added `project: string` to post schema.
- Added `service: string[]` to post schema.
- Updated frontmatter guide to include both fields.

These fields now enable consistent classification for both universal and marketing blog posts.

## 3) Recommended Sanity schema

Use the same fields in Sanity for compatibility with Firefly frontmatter:

```ts
// sanity/schemaTypes/post.ts
import { defineField, defineType } from "sanity";

export const postType = defineType({
  name: "post",
  title: "Post",
  type: "document",
  fields: [
    defineField({ name: "title", type: "string", validation: (r) => r.required() }),
    defineField({ name: "slug", type: "slug", options: { source: "title", maxLength: 96 }, validation: (r) => r.required() }),
    defineField({ name: "published", type: "datetime", validation: (r) => r.required() }),
    defineField({ name: "updated", type: "datetime" }),
    defineField({ name: "description", type: "text" }),
    defineField({ name: "tags", type: "array", of: [{ type: "string" }] }),
    defineField({ name: "category", type: "string" }),
    defineField({ name: "project", type: "string", options: { list: [{ title: "Universal Blog", value: "universal-blog" }, { title: "Marketing Blog", value: "marketing-blog" }] }, validation: (r) => r.required() }),
    defineField({ name: "service", type: "array", of: [{ type: "string" }], options: { layout: "tags" } }),
    defineField({ name: "draft", type: "boolean", initialValue: false }),
    defineField({ name: "lang", type: "string" }),
    defineField({ name: "author", type: "string" }),
    defineField({ name: "sourceLink", type: "url" }),
    defineField({ name: "licenseName", type: "string" }),
    defineField({ name: "licenseUrl", type: "url" }),
    defineField({ name: "comment", type: "boolean", initialValue: true }),
    defineField({ name: "passwordHint", type: "string" }),
    defineField({ name: "body", type: "array", of: [{ type: "block" }] }),
  ],
});
```

## 4) Content model rules

- `project` is single value and mandatory: `universal-blog` or `marketing-blog`.
- `service` is multi-value and optional: examples `sanity`, `vercel`, `seo`, `analytics`, `email`.
- Keep `category` for UI grouping and `tags` for topic keywords.
- Use `lang` for localization routing strategy.

## 5) Migration strategy

1. Keep current markdown flow working (no breaking changes).
2. Add Sanity project and schema above.
3. Export existing markdown metadata and import into Sanity.
4. Introduce a feature flag for content source:
   - `CONTENT_SOURCE=local` (current)
   - `CONTENT_SOURCE=sanity` (new)
5. Roll out per environment:
   - preview uses Sanity first
   - production cutover after parity checks

## 6) GitHub repository and branching

Suggested setup:

- `main` = production
- `develop` = integration
- `feat/sanity-content-source` = Sanity integration
- `feat/marketing-blog-routes` = route and page specialization

Enable:

- Required checks: `pnpm check`, `pnpm build`
- PR template with rollout checklist
- CODEOWNERS for content schema files

## 7) Vercel deployment design

- One Vercel project for main site, optionally one for marketing preview.
- Required environment variables:
  - `SANITY_PROJECT_ID`
  - `SANITY_DATASET`
  - `SANITY_API_VERSION`
  - `SANITY_READ_TOKEN` (if private)
  - `CONTENT_SOURCE`
- Build command: `pnpm build`
- Output: `dist` (already aligned with Astro default output and current `vercel.json`).

## 8) QA checklist before go-live

- `project` and `service` are present and queryable for both blog types.
- Search/filter pages can segment by `project`.
- Feed/SEO metadata reflect selected content source.
- Preview and production parity checks pass for top pages.

## 9) Execution status for this task

Completed in this repository:

- Astro post schema supports `project` and `service`.
- Authoring guide documents both new fields.
- A full Sanity + GitHub + Vercel readiness plan is now included in docs.

Pending manual actions (requires workspace/repo credentials):

- Push branch to target GitHub repository.
- Connect/import repo in Vercel and set environment variables.
- Create/configure Sanity project and dataset.

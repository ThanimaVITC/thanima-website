# Thanima Website

This is the repo for the website of Thanima Club

## What's where

- `web/` is the website.
- `web/src/pages/` has the main pages (Home, Events, Magazine and so on).
- `web/src/content/` is where events, blog posts, people and magazines live, as simple `.md` files.
- `web/src/components/` has the bits we reuse, like cards and the menu.
- `web/src/assets/` is for photos and the logo.
- `api/` is the small backend for the join and contact forms.

You don't need to know all of this to help. Most changes happen in `content/` or `pages/`.

## Running it on your laptop

You'll need Node.js 22.23.4 or newer.

```
cd web
npm install
npm run dev
```

Open http://localhost:4321 and you should see the site.

## Adding an event or blog post

Copy an existing file in `web/src/content/events/` (or `blog/`), rename it, change the details at the top, and write below. That's it, no coding needed.

## Working on something

1. Pick an issue and assign it to yourself.
2. Make a branch: `git checkout -b feat/12-event-page`
3. Push it and open a pull request with `Closes #12` in it.
4. Someone reviews it, then we merge.

Please don't push straight to `main`, it won't let you anyway.

If you are stuck please do ask!
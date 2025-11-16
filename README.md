# loikfekkai.dev

My portfolio, live at [loikfekkai.dev](https://loikfekkai.dev). English and French.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![React](https://img.shields.io/badge/React-18-blue)

## A proof of concept

This site is a playground. I used it to try an MVP-like split (views, presenters, controllers) in a React app, on something small enough to throw away. React has no real MVP, so this is an attempt at the idea, not the textbook pattern.

It is not the most maintainable way to build a portfolio, and I would not do it this way for a client. A page of static content does not need presenters and a service container. The point was to see where the pattern helps and where it only adds files.

## Stack

React, Vite, TypeScript, Tailwind CSS, Headless UI, React Router, i18next, Framer Motion.

## How it is organized

- `src/pages`: one folder per route (about, resume, works, contact).
- `src/shared/components`: views. They take props and render.
- `src/shared/presentation`: the `Presenter` base and the `usePresenter` hook that connects a presenter to a component.
- `src/shared/services`: translation, mailing, notifications, logging, cache, storage.
- `src/shared/composition`: the container that builds the services.
- `src/shared/persistence`: `GlobalStore`, a small subscribable store (language preference, for example).

Controllers handle user input and presenters build what the views display.

## Running it

```bash
git clone https://github.com/Lokicoule/loikfekkai.dev.git
cd loikfekkai.dev
npm install
npm run dev
```

Node 24 is required. `npm test` runs the Vitest suite.

## Inspiration

[DDD Forum](https://github.com/stemmlerjs/dddforumv2)

## License

MIT

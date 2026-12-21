# LedFx frontend

Read [README.md](README.md) and the scripts in [package.json](package.json).
This repository is the React/TypeScript frontend and Electron application.
Use functional components and hooks, descriptive filenames, and the existing
Zustand, Material UI and API patterns.

Use the committed Yarn lockfile. Focused validation commands are
`yarn test:types`, `yarn test:lint` and the relevant `yarn test:unit` selector.
Use `yarn test:pw` only when browser behavior changes and its prerequisites
are available. Inspect lifecycle scripts before builds or dependency installs:
some change package metadata or download assets.

These frontend commands apply only to this Git repository. `LedFx-Backend/`
is an independent repository; its own CLAUDE.md governs backend work. Do not
change or operate the backend, LED devices or other repositories without
explicit scope.

Keep reviews read-only, preserve unrelated work and use synthetic fixtures.
Starting a server, publishing, signing, committing or pushing is not implied
by a request for analysis. Never stop an unrelated process to free a port.
Report checks actually run and any missing dependencies; do not claim runtime
validation from static inspection.

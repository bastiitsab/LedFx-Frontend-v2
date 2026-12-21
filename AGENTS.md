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
is an independent repository; its own AGENTS.md governs backend work. Do not
change or operate the backend, LED devices or other repositories without
explicit scope.

Keep reviews read-only, preserve unrelated work and use synthetic fixtures.
Starting a server, publishing, signing, committing or pushing is not implied
by a request for analysis. Never stop an unrelated process to free a port.
Report checks actually run and any missing dependencies; do not claim runtime
validation from static inspection.

## Code Review Rules

AGENTS.md is instruction routing, not permission configuration. Read the
linked repository contract explicitly; VS Code/Copilot-specific tools named
there are not installed Codex tools. These safety boundaries override legacy
automatic execution, broad staging, arbitrary port kills or merge/deploy steps.
Reviews stay read-only. Report concrete behavioral issues and distinguish
missing evidence from verified failures. Preserve unrelated work and secrets.
No commit, push, merge, release, deployment or live-system operation follows
from loading these files. MCP, trust, sandbox and global settings are unchanged.

CRUSH HACK — FLAT ROOT PROJECT

All original project files are placed in this one directory. There are no subfolders.
Files were flattened from the supplied ZIP. Relative source imports and static asset paths
were adjusted only where necessary to point to the new root-level filenames.

IMPORTANT:
- This is the original React + TypeScript + Vite source project, not a single standalone HTML file.
- It requires dependencies and a build step; GitHub Pages cannot execute TSX directly.
- To build locally: install Node.js, run `npm install`, then `npm run build`.
- Publish the generated `dist` output to GitHub Pages (or configure a GitHub Actions workflow).
- The supplied archive does not contain an Admin Panel page. No admin panel was invented or added.
- Firebase configuration in firebaseCrash.ts is retained from the supplied source.
- Game sound functions are intentionally silent in the supplied source (`src/utils/sound.ts`).

Entry page: index.html
Main application entry: main.tsx

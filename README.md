# OpenArcade

OpenArcade is a map-based browser game with a React interface, a Three.js world, quests, and multiplayer components. `src/App.tsx` coordinates gameplay and the UI, `src/game` contains the simulation and quest logic, and `server.ts` runs the Express and WebSocket server.

## Run locally

Install dependencies with `bun install` using the checked-in Bun lockfile. The dev script launches the server through `tsx`.

```sh
cp .env.example .env
bun run dev
```

Open [localhost:3000](http://localhost:3000). Fill in the environment variables for the features you want to try. `VITE_GOOGLE_MAPS_API_KEY` supplies the browser's Google Maps key, the `FIREBASE_*` values configure Firebase, and `GEMINI_API_KEY` supplies server-side Gemini calls. The package also defines `bun run lint` for type checking and `bun run build` for the Vite build.

[Environment template](.env.example) · [Package scripts](package.json)

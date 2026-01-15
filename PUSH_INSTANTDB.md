Usage: Push InstantDB schema from this repository

Requirements
- Set the admin token in the environment: `INSTANTDB_ADMIN_TOKEN`.
- Node.js installed. This project uses `ts-node` to run the TypeScript script.

Quick run

```bash
npm install
npm run push-instantdb
```

Notes
- The script imports the schema exported from `src/lib/instant.ts`.
- If `@instantdb/admin` exposes a different method name to push/sync schema, edit `scripts/push-instantdb.ts` and adjust the call.

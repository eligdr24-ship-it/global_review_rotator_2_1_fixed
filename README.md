# Global Review Rotator 2.1 — Updated

Changes included:

- Removed the 24-hour link cycle.
- Links and text are removed from the active pool only after clicking **Mark Done + Load Next**.
- Admin dashboard now includes a daily done counter for today + 2 days back.
- Admin dashboard now lists submitted links and submitted content for today + 2 days back.
- Correct folder structure for Node hosting.

## Local test

```bash
ADMIN_PASSWORD=admin123 PORT=3000 node server.js
```

Open:

- User page: `http://localhost:3000`
- Admin page: `http://localhost:3000/admin`

## Deploy

Use a Node.js host such as Render or Railway.

Set environment variable:

```bash
ADMIN_PASSWORD=your-secret-password
```

Many hosts set `PORT` automatically.

## Excel format

Use two sheets:

- `Links` — column A contains links
- `Texts` — column A contains text suggestions

Uploading new Excel data resets progress.

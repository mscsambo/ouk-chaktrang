# អុកចត្រង្គខ្មែរ · Ouk Chaktrang

Full source export of release **28**, matching the live site snapshot at commit
`fc8872c23490e21826d7d9145078f973add238c3`.
Export date: 27 October 2026.

Live app: https://ouk-chaktrang.leakhenamae22.chatgpt.site/

## Included in this release

- Beginner, medium and advanced AI, plus a practice guide.
- Public rooms: create, choose a side, join an open seat, or watch a match.
- Rematches in the same room, room comments and notifications.
- Named profiles, win/loss records, and permanent accounts using email codes.
- Admin badge and the existing admin-only partner-game guide.
- Counting alerts, visible counting status and move sounds.
- Mobile layout with a pinned board and Game settings.
- Ivory and purple illustrated pieces, the larger king from release 28, and the horse home-screen icon.

## Upload to your existing GitHub project

Extract this ZIP first. Copy the **contents** of `ouk-chaktrang-source-v28`
into your existing repository root, where `package.json` belongs. Do not upload
just the ZIP or put the whole project inside another nested folder.

Keep your existing `.git` folder, real environment files, GitHub workflows and
hosting configuration. The ZIP contains no `.git` folder or real credentials.
It includes `.openai/hosting.json`, which the existing build script requires;
keep that file in the source tree. It identifies the existing Sites project.

For Windows PowerShell, open your existing repository folder and create a branch
before copying the extracted files:

```powershell
Set-Location "C:\path\to\your-existing-repository"
git status
git switch -c update/ouk-chaktrang-v28
```

If `git status` shows your own unfinished changes, commit or save them before
copying. Copy the extracted files into that folder, replacing the older app
files, then run:

```powershell
npm ci
npm run build
npm test
node tests/artwork.test.mjs
git diff --stat
git status --short
```

Review the listed changes. Then commit and push the branch to the remote already
configured for your repository:

```powershell
git add .
git commit -m "Update Ouk Chaktrang to release 28"
git push -u origin HEAD
```

Open the branch on GitHub and create a pull request into your usual branch.
No force push or repository reinitialization is needed.

GitHub Desktop is also suitable: open the existing repository, create a branch,
copy these files into its local folder, review the changes, commit and push.
Uploading source to GitHub does not by itself update the live game; that depends
on the deployment workflow already connected to your repository.

## Build

Use Node.js 24 and npm. From the project root:

```sh
npm ci
npm run build
```

The build generates `dist/server/index.js`: a Cloudflare Worker with the public
assets embedded. It also includes the Sites metadata and D1 migrations under
`dist/.openai/`. Generated files and installed dependencies are ignored by Git.

This is a full-stack Worker app. GitHub stores the source; a static HTML host
alone cannot run the multiplayer, profiles or comments APIs.

## Runtime and data

The deployed server needs a Cloudflare D1 database bound as **DB**. The schema
and six migration files are included under `db/` and `drizzle/`.

Email accounts use the runtime variables documented in `.env.example` and
[docs/account-setup.md](docs/account-setup.md):

| Variable | Purpose |
| --- | --- |
| `SUPABASE_URL` | Existing Supabase project URL |
| `SUPABASE_PUBLISHABLE_KEY` | Supabase publishable key |
| `AUTH_EMAIL_READY` | Set to the string `true` after email delivery is configured |

Set the actual values in your hosting environment. The game does not require a
Supabase service-role key or database password. SMTP credentials remain in the
auth provider settings.

The ZIP contains **source and schema, not live database records, user accounts,
or hosting secrets**. Keeping the existing hosting and database preserves the
current data. Moving to a new database requires a separate data migration;
applying these schema files to an empty database does not restore player data.

## Optional: use your own Cloudflare Worker

`wrangler.jsonc.example` is an optional starting point for a separate Worker
installation. Copy it to `wrangler.jsonc`, fill in your D1 database ID, and keep
the `DB` binding name. Use your own project name. Preserve any existing Wrangler
configuration if your repository already has one.

For local development after configuration:

```sh
npx wrangler@4 d1 migrations apply DB --local
npx wrangler@4 dev
```

Copy `.env.example` to `.dev.vars` to supply local values when testing email
accounts. Keep `.dev.vars` out of Git. This configuration is an example; this
export was build-tested, but it has not been deployed into your Cloudflare account.

Review remote database selection and existing migration history before applying
migrations remotely. The current live site does not need a new database just to
store its source on GitHub.

Official configuration references:
- https://developers.cloudflare.com/workers/wrangler/configuration/
- https://developers.cloudflare.com/d1/reference/migrations/

## Source layout

| Path | Contents |
| --- | --- |
| `public/` | Board UI, Khmer/English labels, mobile layout, sounds, AI and guide workers |
| `public/pieces/` | Piece atlas, retained SVG assets and license/attribution files |
| `public/icons/` | Horse favicon and phone icons |
| `server/` | Worker routes, rooms, comments, profiles and account verification |
| `db/`, `drizzle/` | Database schema and migrations |
| `scripts/build.mjs` | Frontend dependency and Worker bundling |
| `tests/` | Existing engine, UI, server, account and artwork checks |
| `artwork/` | Original approved piece and icon artwork |
| `docs/` | Account setup and historical project notes |

## Verification

Run `npm run` to list the existing test commands. Artwork checks require a build:

```sh
npm test
npm run build
node tests/artwork.test.mjs
```

Database tests use Node's built-in SQLite support. These tests simulate external
services; they do not send real verification emails.

The runtime source, migrations, assets and package lock in this export are
unchanged from release 28. Export-only changes are this README, expanded Git
ignore rules, historical README placement, the optional Wrangler example, and
`SOURCE_VERSION.json`.

Retain all supplied asset attribution and license files when redistributing.

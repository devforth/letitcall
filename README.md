# Let It Call

A SvelteKit and Go scheduling application. The production image compiles the Svelte portal, embeds it in the Go binary, and serves the UI and JSON API from one HTTP process.



## Docker

```sh
docker build -t letitcall .
docker run --rm -p 8080:80 \
  -v letitcall-data:/data \
  -e FIRSTUSER__CREDENTIALS__EMAIL=owner@example.com \
  -e FIRSTUSER__CREDENTIALS__PASSWORD='replace-with-at-least-12-characters' \
  letitcall
```

The server listens on `HTTP__PORT` (default `80`). LevelDB data is stored at `STORAGE__LEVELDB__PATH` (`/data` in Docker). Each logical table has its own LevelDB database. User avatars and brand logos are stored under `content/avatars` and `content/logos`.

## Configuration

All backend settings use structured uppercase environment variables:

| Name | What it does | Default value |
| --- | --- | --- |
| `HTTP__PORT` | Sets the HTTP server port. | `80` |
| `HTTP__BASE__URL` | Sets the full public application URL, including any path prefix, for example `https://calls.example.com/letitcall`. | `http://127.0.0.1:41783` |
| `STORAGE__LEVELDB__PATH` | Sets the directory containing the LevelDB databases. | `./data` (`/data` in Docker) |
| `FIRSTUSER__CREDENTIALS__EMAIL` | Sets the email of the user created when the users table is empty. Must be set together with the first-user password. | Not set |
| `FIRSTUSER__CREDENTIALS__PASSWORD` | Sets the password of the user created when the users table is empty. Must be set together with the first-user email. | Not set |
| `LOGIN__SESSION__TTL` | Sets how long an authenticated session remains valid. | `24h` |
| `LOGIN__PASSWORD__MAX_ATTEMPTS` | Sets the number of failed password attempts allowed before login is temporarily locked. | `5` |
| `LOGIN__PASSWORD__LOCKOUT` | Sets how long a password login remains locked after reaching the failed-attempt limit. | `15m` |
| `LOGIN__OAUTH__GOOGLE__CLIENT_ID` | Sets the Google OAuth client ID and enables Google login when the client secret is also set. | Not set |
| `LOGIN__OAUTH__GOOGLE__CLIENT_SECRET` | Sets the Google OAuth client secret. Must be set together with the client ID. | Not set |
| `AUDITLOG__RETENTION__LEVELDB__MAX_ITEMS` | Sets the maximum retained backoffice audit-log entries. | `10000` |
| `MAILING__SENDING__MAILGUN__API_KEY` | Enables Mailgun booking notifications. Must be set with the Mailgun base URL, domain, and sender. | Not set (email delivery is skipped) |
| `MAILING__SENDING__MAILGUN__BASE_URL` | Sets the regional Mailgun API origin: `https://api.eu.mailgun.net` for EU or `https://api.mailgun.net` for US. | Not set |
| `MAILING__SENDING__MAILGUN__DOMAIN` | Sets the Mailgun sending domain only, for example `talk.devforth.io` (not an API URL). | Not set |
| `MAILING__SENDING__MAILGUN__FROM` | Sets the Mailgun From address, such as `Let It Call <bookings@example.com>`. | Not set |
| `BOOKING__CUSTOM_JS__PATH` | Sets the path of a JavaScript file served at `/custom.js` and loaded only on public booking pages (`/book/...`). See [Custom JS](#custom-js). | Not set |
| `BOOKING__CUSTOM_JS__ORIGINS` | Sets space-separated origins the custom JS needs. They are added to `script-src`, `connect-src`, and `img-src` on booking pages only. | Not set |

Set `MAILING__SENDING__MAILGUN__DOMAIN` to the sending domain only, without a scheme, path, or `/messages` suffix.

To enable Google OAuth, set both Google settings and add this authorized redirect URI to the Google client:

```text
{HTTP__BASE__URL}/auth/google/callback
```

For example, `HTTP__BASE__URL=https://your-host.example/letitcall` produces `https://your-host.example/letitcall/auth/google/callback`.

The requested scopes include identity and permission to manage Google Calendar events. OAuth state uses PKCE. Google tokens are encrypted with a random key generated on first use and kept in `google-token.key` under `STORAGE__LEVELDB__PATH`; persist the data directory across restarts.

When a booking is created, Mailgun delivery and Google Calendar delivery run in parallel. Email is sent to every event-type recipient when Mailgun is configured. A Google Calendar event is added separately to each recipient whose user account is Google-connected; recipients without a Google connection are silently skipped.

## AI agents (MCP)

Open **Connect AI** in the account menu to connect Claude Code, Codex, or another MCP client. The MCP server URL is `{HTTP__BASE__URL}/api/mcp`; agents sign in with OAuth and act as the approving user.

## Custom styles

Optional. Add `/custom.css` to the container to override portal styles:

```css
/*
	Custom Let It Call styles, served at /custom.css and loaded before the portal styles.

	For agents: the markup you style is the Svelte portal at
	https://github.com/devforth/letitcall/tree/main/portal/src
		routes/layout.css    global classes (.button-primary, ...) and theme variables (--color-*)
		lib/components/ui/   reusable controls: Button, Input, Select, Checkbox, Calendar, Dialog
		lib/components/      feature blocks: AppShell, BookingList, EventTypeEditor, ...
		routes/              pages: (app)/ back office, book/ public booking, event/ booking management, auth/ login
	Portal rules use !important inside Tailwind cascade layers, so keep every rule in
	@layer custom and mark each declaration !important. Native CSS nesting works.
*/

@layer custom {
	.button-primary {
		background: linear-gradient(135deg, #7c3aed, #db2777) !important;
		border-color: transparent !important;
	}
}
```

Mount it:

```sh
docker run ... -v "$PWD/custom.css:/custom.css:ro" devforth/letitcall
```

Or extend the image:

```dockerfile
FROM devforth/letitcall
COPY custom.css /custom.css
```

## Custom JS

Optional. Set `BOOKING__CUSTOM_JS__PATH` to load a script on public booking pages (`/book/...`) only. It never runs on the event page: its URL holds a secret that lets anyone edit or cancel the booking, so it must not reach analytics.

After a booking is created, the portal calls `window.letitcall.onBooked(booking)` if the script defines it, waits for the returned promise (at most 2 seconds, as ad blockers can keep it pending), and then opens the event page with a full page load.

| `booking` field | Value |
| --- | --- |
| `id` | Booking ID |
| `eventSlug` | Event type slug, as in `/book/{eventSlug}` |
| `title` | Event type name |
| `durationMinutes` | Event type duration in minutes |
| `time`, `endTime` | Start and end in UTC, for example `2026-12-04T10:00:00Z` |
| `attendeeTimezone` | IANA timezone chosen by the attendee |
| `attendeeName`, `attendeeEmail` | Attendee name and email (personal data) |
| `guestEmails` | Guest emails (personal data) |
| `notes` | Attendee notes (personal data), absent when empty |
| `recipientEmails` | Event type host emails |
| `createdAt`, `updatedAt` | Creation and update time in UTC |

Google Analytics and most analytics tools forbid personal data: send fields such as `eventSlug` and `durationMinutes`, never names, emails, or notes.

Google Analytics 4 `custom.js`:

```js
const measurementId = 'G-XXXXXXXXXX';

window.dataLayer = window.dataLayer || [];
function gtag() {
	dataLayer.push(arguments);
}
gtag('js', new Date());
gtag('config', measurementId);

const gtagScript = document.createElement('script');
gtagScript.async = true;
gtagScript.src = `https://www.googletagmanager.com/gtag/js?id=${measurementId}`;
document.head.append(gtagScript);

window.letitcall = {
	onBooked: (booking) =>
		new Promise((resolve) => {
			gtag('event', 'generate_lead', {
				call_type: booking.eventSlug,
				duration_minutes: booking.durationMinutes,
				event_callback: resolve
			});
		})
};
```

Mount it with the Google Analytics origins:

```sh
docker run ... \
  -v "$PWD/custom.js:/custom.js:ro" \
  -e BOOKING__CUSTOM_JS__PATH=/custom.js \
  -e BOOKING__CUSTOM_JS__ORIGINS='https://www.googletagmanager.com https://*.google-analytics.com https://*.google.com' \
  devforth/letitcall
```

## For Developers

VS Code starts the portal on `41783` and API on `41784`. To run manually:

```sh
# Terminal 1
cd api
go run ./cmd/server

# Terminal 2
cd portal
pnpm install
pnpm run dev --host 127.0.0.1 --port 41783 --strictPort
```

Open `http://127.0.0.1:41783`; default login is `admin@example.com` / `admin`. There is no signup: the first user comes from `FIRSTUSER__CREDENTIALS__EMAIL` and `FIRSTUSER__CREDENTIALS__PASSWORD`; add later users in Users. Set the product name and logo in Branding. Manage event types in Scheduling and book at `/book/{event-slug}`.

Locally, [custom styles](#custom-styles) come from `api/custom.css` (the Go API working directory); it is excluded from Docker builds.

### Google OAuth test credentials

Create a Web OAuth client, add the Google account as an OAuth test user, and register:

Enable the [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com) for your Google Cloud Console project after creating the OAuth credentials.

```text
http://127.0.0.1:41783/auth/google/callback
```

```dotenv
# api/.env.local
LOGIN__OAUTH__GOOGLE__CLIENT_ID=your-client-id
LOGIN__OAUTH__GOOGLE__CLIENT_SECRET=your-client-secret
```

Do not commit credentials. Restart `Dev: Go API (41784)` and create a user with the Google account's email before signing in; Google login does not create users.

### Test and publish

```sh
cd api && go test ./...
cd ../portal && pnpm run check && pnpm run build
```

```sh
# Set VERSION and PACKAGE_NAME in publish.sh first.
./publish.sh
```

# MediaBox (`droplinks`) — Feature Requirements Specification

This document defines the functional, security, and operational feature requirements of **MediaBox** (deployed as `droplinks.site`), derived from the implemented FastAPI backend, Nuxt/Vue frontend, database schema, and deployment configuration.

---

## 1. User Roles & Access Model

| Role | Identification | Capabilities |
| :--- | :--- | :--- |
| **Guest** | Unauthenticated visitor | Uses `/free` to download low-resolution media ephemerally without persistence or an account; can view public feedback (`/feedback`) and submit feedback. |
| **Member** | Authenticated user (`is_admin = false`) | Accesses personal library (`/`), background removal (`/remove-bg`), categories (`/categories`), hidden vault (`/hidden`), profile settings (`/profile`), and feedback (`/feedback`), subject to role default permissions and per-user overrides. |
| **Delegated Admin** | Member or admin with explicit `permissions` overrides | Gains access only to the specific `/admin` tabs and endpoints permitted by their `permissions` map; cannot edit full admins or other privileged accounts. |
| **Full Administrator** | `is_admin = true` and `permissions = null` | Unrestricted access to all user features, all `/admin` management tabs, global default member permissions, and site branding (`/profile?tab=branding`). The **first registered account** automatically becomes a Full Administrator. |

### 1.1 Granular Permission Matrix (`app/permissions.py`)

Permissions follow `<section>.<action>` rules; any non-`view` action also requires `<section>.view`.

- **Member sections** (enabled by default in `STANDARD_PERMISSIONS`, customizable globally by a Full Admin via `/admin/default-permissions`):
  - `media`: `view`, `create`, `edit`, `delete`
  - `categories`: `view`, `create`, `edit`, `delete`
  - `public_feedback`: `view`, `create`
- **Administrative sections** (off by default for members):
  - `dashboard.view`
  - `downloads.view`
  - `feedback`: `view`, `create`, `edit`, `delete`
  - `users`: `view`, `create`, `edit`, `delete`
  - `plans`: `view`, `create`, `edit`, `delete`
  - `payments`: `view`, `edit`

---

## 2. Authentication, Account Management & Security

### 2.1 Registration & Login
- **Registration (`/register`, `POST /api/auth/register`)**:
  - Requires unique `email`, `username` (2–80 chars), and `password` (6–128 chars).
  - Passwords are hashed using `pbkdf2_sha256`.
  - Returns a Bearer JWT (`access_token_expire_minutes`, default 7 days / 10,080 minutes) stored in cookie `mediabox_token`.
- **Login (`/login`, `POST /api/auth/login`)**:
  - Authenticates email/password.
  - Suspended accounts (`is_suspended = true`) must be rejected with HTTP `403` (`"This account has been suspended."`), checked on login and on every authenticated request.
- **Route Protection**:
  - Client middleware redirects unauthenticated requests from `/` to `/free` and other protected routes to `/login`.

### 2.2 Password Reset (`POST /api/auth/forgot-password`, `POST /api/auth/reset-password`)
- Requires SMTP configuration (`SMTP_HOST`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM_EMAIL`); returns HTTP `503` if unavailable.
- Always returns a generic confirmation message to prevent account enumeration.
- Rate-limited to one reset request per account per `60` seconds.
- Generates a single-use token (`<user_id>.<random>`) stored as a SHA-256 digest bound to the user's email and current password hash, expiring after `PASSWORD_RESET_EXPIRE_MINUTES` (default `30`, allowed `5–1440`).
- Reset link delivers the token in the URL fragment (`<FRONTEND_URL>/reset-password#token=...`) and `/reset-password` sets `meta[name="referrer" content="no-referrer"]` and strips the hash from browser history on load.
- Confirming a reset or changing a password increments `session_version`, immediately invalidating all existing JWTs, media tokens, and active WebSocket sessions.

### 2.3 Profile & Avatar (`/profile`, `PATCH /api/auth/me`, `/api/auth/me/avatar`)
- Users can update `username`, `email` (must remain unique), and `password` (requires `current_password`; changing password signs the user out and redirects to `/login?password_changed=1`).
- **Avatar Management**: Users can upload (`PUT /api/auth/me/avatar`) or remove (`DELETE /api/auth/me/avatar`) a profile picture (`image/*` only, max `5 MB` `AVATAR_MAX_BYTES`). Missing avatars render username initials.

### 2.4 Media Token & SSRF Guard
- **Scoped Media Tokens (`POST /api/auth/media-token`)**: Mints a 10-minute (`MEDIA_TOKEN_EXPIRE_MINUTES = 10`) JWT with `scope: "media"` for `<img>`, `<video>`, `<a download>`, and WebSocket `?token=` query parameters. Long-lived access JWTs are rejected on query-parameter media endpoints.
- **SSRF Protection (`app/services/ssrf.py`)**: Inspects resolved IP addresses on initial requests and every HTTP redirect hop; rejects non-global/private addresses (`not ip.is_global`) unless `ALLOW_PRIVATE_URLS=true`.
- **Ownership Isolation**: Accessing another user's download or category returns HTTP `404` (`owned_or_404`) rather than `403`.

---

## 3. Guest (Unauthenticated) Downloader

- **Route & Endpoints**: `/free`, `GET /api/public/limits`, `POST /api/public/download`.
- **Supported Sources**: Direct media links (rejects HTML web pages), Pinterest pins (`pinterest.*` / `pin.it`), and `yt-dlp`-allowlisted hosts.
- **Quality Limits**: Restricted to `720` (`720p`) and `480` (`480p`, default). Higher resolutions (`1080p`, `1440p`, `4K`, `Best`) remain visibly locked in the UI to prompt sign-up.
- **Rate Limiting**: In-memory per-IP cap of `5` downloads per `600` seconds (`429 Too Many Requests` when exceeded). Invalid quality choices are rejected before consuming rate-limit quota.
- **Ephemeral Delivery**: Downloads synchronously to a temporary directory (`mediabox-guest-*`), streams back via `FileResponse`, and deletes the temporary folder immediately after transmission.
- **Browser Actions**: Supports saving the downloaded file locally and invoking the native share sheet (`navigator.share({ files })`) on compatible devices.

---

## 4. Authenticated Media Library & Download Engine

### 4.1 Submitting & Uploading Media (`/`, `POST /api/downloads`, `/batch`, `/upload`)
- **Single URL Download (`POST /api/downloads`)**: Queues an `http`/`https` URL with optional `title` and target `quality` (`480`, `720`, `1080`, `1440`, `2160`, or `null`/Best).
- **Batch Download (`POST /api/downloads/batch`)**: Accepts `1–50` whitespace- or comma-separated URLs in one submission at a selected quality.
- **Local File Upload (`POST /api/downloads/upload`)**: Accepts multiple `video/*`, `audio/*`, or `image/*` files up to `MAX_DOWNLOAD_SIZE_MB` (default `2048 MB`), creating `completed` records immediately with generated thumbnails.
- **Resolution Limiter (`limit_video_quality`)**: Restricts `yt-dlp` format selection so the shorter video dimension (`min(width, height)`) is at or below the requested quality ceiling, handling both landscape and portrait videos.

### 4.2 Source Handlers
- **Direct HTTP Streaming (`downloader.py`)**: Streams chunks (`256 KB`), updates DB progress every `1 MB`, enforces `MAX_DOWNLOAD_SIZE_MB`, rejects HTML responses, and supports HTTP `Range` resumption (`206 Partial Content`) on retry.
- **Video Platform Extraction (`extractor.py`)**: Uses `yt-dlp` for hosts in `YTDLP_HOSTS` (default: `tiktok.com, facebook.com, fb.watch, youtube.com, youtu.be, pornhub.com, instagram.com`, subdomains included). Supports:
  - Optional Netscape cookies file (`YTDLP_COOKIES_FILE`) for login-gated content.
  - JS runtime auto-detection (`deno`, `node`, `bun`) and `YTDLP_REMOTE_COMPONENTS` (default `ejs:github`) for YouTube challenge solving.
  - User-Agent rotation across 4 Chrome versions with exponential backoff on transient TikTok extraction errors.
- **Pinterest Pins (`pinterest.py`)**: Resolves `pin.it` short links and `/pin/<id>` URLs; routes video/carousel pins through `yt-dlp` and downloads the highest-resolution image/GIF rendition (`orig` down to `170x`) directly. Rejects profile/board URLs.
- **TikTok Photo Slideshows (`tiktok_photos.py`)**: Detects `/@<user>/photo/<id>` URLs (and short links redirecting to them), extracts all `imagePost.images[]` slides, stores ordered paths in `Download.slides`, sets `file_path` to slide 1, and serves each slide via `GET /api/downloads/{id}/slide/{index}`.

### 4.3 Worker Pool, Control & Real-Time Updates
- **Bounded Queue (`jobs.py`)**: Fixed daemon worker pool sized by `MAX_CONCURRENT_DOWNLOADS` (default `3`). Unfinished `queued`/`downloading` jobs are marked `failed` on server restart (`reset_interrupted`) so users can retry them.
- **Pause / Cancel & Retry (`POST /{id}/cancel`, `POST /{id}/retry`)**: Cooperative cancellation stops active downloads/conversions/cutouts at checkpoints. Direct downloads preserve partial files on disk for HTTP `Range` resume.
- **Live Progress (`WS /api/ws/progress?token=...`)**: Pushes full snapshots every `1.0s` while any job is `queued` or `downloading`, and every `5.0s` when idle. Frontend falls back to `2s` polling when WebSocket is disconnected and refreshes the media token every `8` minutes.

### 4.4 Library Organization & Bulk Operations
- **Filtering & Search**: Filter tabs for `all`, `favorites`, `active`, and `failed` (with live counts), category filter pill, and debounced (`300ms`) server-side search (`?search=`) matching `title`, `filename`, or `url`.
- **Pagination**: Displays `20` cards initially with a `More (N)...` button to load increments of `20`.
- **Card Actions**: Favorite toggle (`PATCH /{id}/favorite`), category tagging (`PATCH /{id}/category`), hide (`PATCH /{id}/hide`), inspect metadata (`InfoDialog`), convert, retry/cancel, save/export, and delete (`DELETE /{id}`, removes file, thumbnail, and slideshow files from disk).
- **Bulk Selection**: Toggle selection mode, `Select all` across all filtered pages, and `Delete selected` with confirmation.

---

## 5. Media Conversion & AI Background Removal

### 5.1 Format Conversion (`POST /api/downloads/{id}/convert`, `converter.py`, `ffmpeg.py`)
- Converts completed `video/*` or `audio/*` records into new derived download records:
  - **From Video**: `mp4` (`libx264` + `aac`, `+faststart`, even-dimension scaling), `webm` (`libvpx` + `libvorbis`), `gif` (`12 fps`, `480px` width), `mp3`, `m4a`, `wav`.
  - **From Audio**: `mp3`, `m4a`, `wav`.
- Tracks conversion percentage against source duration (`ffprobe` + FFmpeg `-progress pipe:1`).
- Generates `480px`-wide thumbnails (`make_thumbnail`) for images and videos (sampling at `1s`).

### 5.2 Background Removal Studio (`/remove-bg`, `POST /api/downloads/{id}/remove-background`, `bgremove.py`)
- Dedicated UI and job scope (`job_kind`: `cutout_src` for uploaded source images, `cutout` for output PNGs) so cutouts stay isolated from the main media library list.
- Accepts image uploads (click or drag-and-drop) and produces transparent PNGs (`*-nobg.png`) with alpha-preserving PNG thumbnails.
- **Quality Tiers** (`rembg` CPU ONNX sessions cached per model):
  - `fast`: `u2netp`
  - `good` (default): `u2net`
  - `best`: `isnet-general-use` with `alpha_matting=True`
- **Comparison Stage**: Interactive before/after wipe slider (`0–100`) over a transparency checkerboard, plus cutout history cards.

---

## 6. Media Playback, Image Lightbox & File Saving

### 6.1 Persistent Media Player (`MediaPreview.vue`)
- Mounted at the root app shell (`app.vue`) so audio/video playback continues across page navigation.
- Features:
  - Playlist synced with the active library view/filter.
  - `Prev` / `Next` controls and keyboard navigation (`Escape`, `ArrowLeft`, `ArrowRight`).
  - `Auto next` toggle persisted in `mediabox_auto_next` cookie (advances until the end of the playlist; loops current item when disabled).
  - Collapsible floating **mini-player** that preserves playback state without reloading the media element.

### 6.2 Image Lightbox (`ImagePreview.vue`)
- Dedicated viewer for images and multi-image TikTok slideshows (`N / M photos` counter).
- Features:
  - Zoom (`1x–8x` via mouse wheel or `+`/`-`/`0`) and pointer drag-to-pan.
  - Keyboard stepping (`ArrowLeft` / `ArrowRight`) across slideshow frames or gallery images.
  - Toggleable `Alpha` checkerboard background for transparent PNGs/WebPs/cutouts.
  - Per-slide saving for multi-image posts (`filename-<index>.jpg`).

### 6.3 Save Location Preferences (`/profile?tab=saving`, `useSavePrefs.ts`, `useSaveFile.ts`)
Stored per browser in `localStorage` (`mediabox-save-prefs`):
- **Default**: Standard browser download (`href` + `download`).
- **Custom Folder (`POST /api/downloads/{id}/export`)**: Backend copies completed files into a user-configured absolute local directory without overwriting existing files (`name (2).ext`). Single queued downloads auto-export when finished.
- **Ask Every Time**: Uses Chromium's `showSaveFilePicker` API (supports arming a save destination when queueing a download, or falls back to standard download on unsupported browsers).

---

## 7. Organization: Categories & Hidden Vault

### 7.1 Categories (`/categories`, `/api/categories`)
- Each user gets `10` seeded default tags on first view: `Coding`, `Fresh`, `Fun`, `View`, `Techs`, `War`, `Top`, `Car`, `cuties`, `Memes`.
- Users can create, rename, recolor (`#rrggbb` hex with 10 presets), delete, and reorder (`PUT /api/categories/reorder`) their categories.
- Category names are case-insensitively unique per user (`1–50` chars).
- Renaming a category updates all tagged downloads; deleting a category untags downloads without deleting the media.

### 7.2 Hidden Vault (`/hidden`, `PATCH /api/downloads/{id}/hide`)
- Any download can be hidden from `/` (`is_hidden = true`) and viewed/managed exclusively on `/hidden` (supports search, favorites filter, preview, restore/unhide, and delete).
- **Vault Lock (`/profile?tab=hidden`, `/api/auth/me/hidden-password`, `/api/auth/verify-hidden-password`)**:
  - Users can set, update, or remove a dedicated vault password.
  - When enabled, `/hidden` stays locked until verified (accepts either the hidden password or the user's account password) and automatically re-locks when navigating away.

---

## 8. Subscriptions, Paid Mode & Payments

### 8.1 Quality Paywall (`paid_mode`)
- Controlled globally by `AppSetting["paid_mode"]` (default `"1"` / enabled).
- When `paid_mode` is enabled:
  - Free accounts (`not is_admin and not is_premium`) are capped at `720p` (`480`, `720`); requesting `1080`, `1440`, `2160`, or `""` (Best) fails with HTTP `402 Payment Required` on create, batch, and retry.
  - Selecting a locked quality in the UI opens `UpgradeDialog.vue`.
- When `paid_mode` is disabled, all authenticated members can use any quality tier.

### 8.2 Plans & Subscriptions (`Plan`, `plans.py`)
- Default seeded plans: `week` (7 days), `3weeks` (21 days), `month` (30 days), `year` (365 days), starting at price `0`.
- Admins can create plans (`POST /api/admin/plans`), update `price` or `is_free` (`PATCH /api/admin/plans/{code}`), and soft-delete plans (`DELETE /api/admin/plans/{code}` sets `is_active = false` to preserve payment history).
- Applying a plan sets or **extends** `user.premium_until` (if currently active, adds `plan.days` onto the existing expiry rather than overwriting remaining days). `is_premium` is computed dynamically from `premium_until > now`.

### 8.3 Payment Submissions (`UpgradeDialog.vue`, `/api/payments`)
- Available methods:
  - `qr`: Displays `/payment-qr.svg` with the server-configured plan price.
  - `cash`: Available only when `AppSetting["cash_enabled"] == "1"`.
  - `free`: Allowed only for plans flagged `is_free = true`.
- Duplicate submissions for the same user and plan within `60` seconds return the existing record.
- Price is always taken from the database `Plan` row. Current workflow records the payment as `approved` and applies the plan immediately on submission, while retaining `/admin/payments/{id}/approve` and `/reject` endpoints for legacy `pending` rows.

---

## 9. Feedback & Reviews

- **Public Feedback (`/feedback`, `/reviews` 301 redirect, `/api/feedback`)**:
  - Publicly lists published feedback (`is_published = true`) filterable by category: `all`, `suggestion`, `bug`, `general`, `praise`.
  - Anyone (or signed-in users with `public_feedback.create`) can submit a `1–5` star rating, message (`1–1000` chars), category, and optional name/email (auto-populated from account if logged in, or `"Anonymous"`).
  - Signed-in users with `public_feedback.view` can fetch their own submissions (`GET /api/feedback/me`).

---

## 10. Administration & Site Branding (`/admin`, `/profile?tab=branding`)

- **Dashboard & Analytics (`GET /api/admin/stats`, `GET /api/admin/analytics`)**:
  - Summary cards: total users, downloads, feedback count, completed storage bytes, favorites, and status counts (`queued`, `downloading`, `completed`, `failed`).
  - Monthly downloads and new registrations chart with presets (`This month`, `6 months`, `12 months`) and custom date ranges up to 10 years (`120` months).
- **User Management (`/api/admin/users`)**:
  - Create users (`POST`), edit username/email/admin status/suspension/plan grant or clear/direct password reset/per-user permissions (`PATCH`), trigger password reset email (`POST /{id}/password-reset`), and delete user accounts along with all owned media files and avatar (`DELETE`).
  - Safety guards block self-suspension, self-demotion, self-deletion, changing own permissions, or removing/suspending the last active Full Admin.
- **Downloads Monitor (`GET /api/admin/downloads`)**:
  - Paginated view (`20`, `50`, `100` rows per page; API max `200`) across all users with status and date-range filters.
- **Feedback Moderation (`/api/admin/feedback`)**:
  - View all feedback (published & drafts), filter by status/category, create, edit, publish/unpublish, and delete entries.
- **Payments & Plans Tabs**:
  - Inspect payment logs, review legacy pending claims, toggle `cash_enabled` and `paid_mode`, and manage plan catalog.
- **Site Branding (Full Admin only, `/profile?tab=branding`)**:
  - Customize `site_title` (`1–60` chars, default `MediaBox`, stored in `<MEDIA_DIR>/branding/title.txt`) via `PUT`/`DELETE /api/admin/branding/title`.
  - Upload/remove custom site logo (`image/*` up to `5 MB`, stored in `<MEDIA_DIR>/branding/logo.*`) via `PUT`/`DELETE /api/admin/logo`; dynamically overrides navbar mark and browser favicon.

---

## 11. Non-Functional, Configuration & Deployment Requirements

### 11.1 UI & User Experience
- Dark-first theme (`mediabox_theme` cookie) with light mode toggle (`data-theme`), local `Archivo` and `IBM Plex Mono` typography, responsive mobile/desktop navigation, and `BackToTop` control.
- Production frontend build pins `nuxt@4.5.0` and `vite@8.1.5` (with `vue-router` SSR transpilation) to prevent SSR bundling errors.

### 11.2 Configuration & Runtime Dependencies
- **Backend Environment (`backend/.env` / `.env.production`)**: `SECRET_KEY`, `DATABASE_URL` (SQLite default, MySQL `utf8mb4` or PostgreSQL supported), `DATABASE_PASSWORD`, `MEDIA_DIR`, `CORS_ORIGINS`, `FRONTEND_URL`, `MAX_DOWNLOAD_SIZE_MB` (`2048`), `MAX_CONCURRENT_DOWNLOADS` (`3`), `YTDLP_HOSTS`, `YTDLP_COOKIES_FILE`, `YTDLP_REMOTE_COMPONENTS` (`ejs:github`), `ALLOW_PRIVATE_URLS` (`false` in production), and `SMTP_*` settings.
- **System Dependencies**: Python 3.12+ (`3.12` in Docker, `3.13` noted for local setup), Node.js 22, `ffmpeg`/`ffprobe`, MySQL 8 (local dev/prod), and a JS runtime (`deno`, `node`, or `bun`) for YouTube extraction.

### 11.3 Deployment & Verification
- **Local Development (`dev.sh`)**: Starts FastAPI (port `8005+`) and Nuxt dev server (port `3005+`) against local MySQL `mediabox`, blocks `root` execution without `SUDO_USER`, auto-picks free ports, and synchronizes `NUXT_PUBLIC_API_BASE` and `CORS_ORIGINS`.
- **Docker Compose**:
  - `docker-compose.yml`: MySQL 8, FastAPI backend, Nuxt frontend, Nginx reverse proxy on port `80`.
  - `docker-compose.production.yml`: Adds Caddy automatic HTTPS (`DOMAIN`), `NUXT_PUBLIC_COOKIE_SECURE=true`, `ALLOW_PRIVATE_URLS=false`, healthchecks, and persistent volumes (`mysql_data`, `media_data`, `caddy_data`, `caddy_config`).
- **Systemd Deployment (`deploy/systemd/`)**: `mediabox.service` (`1` download worker, single-threaded BLAS for `rembg`) and `mediabox-web.service` (built `.output/server/index.mjs` capped at `--max-old-space-size=128`).
- **Production Verification (`npm --prefix frontend run check:production -- https://droplinks.site`)**: Verifies `/login` serves compiled production assets (no Vite dev artifacts or `localhost` API base) and `/api/health` returns `status: "ok"`.

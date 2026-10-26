# API Reference

All `/api/v1/*` routes require a JWT (`Authorization: Bearer <token>` **or** an httpOnly auth cookie) except `/auth/*`. A cookie-only, state-changing request must also carry a valid double-submit CSRF token — see [Authentication](Authentication). Interactive docs: `GET /api-docs` (Swagger UI), raw spec at `GET /api-docs.json`.

Every response uses the shared envelope — success `{ success:true, message, data, meta? }` (lists: `data: []` + `meta: { page, limit, total, totalPages }`), error `{ success:false, error:{ code, message, details? } }`. See [API Response & Error Standard](API-Response-and-Error-Standard).

## Auth — `/api/v1/auth` (rate limit: 150 req/15min)

| Method | Path | Description |
|---|---|---|
| POST | `/register` | Create account. Body: `{ email, password, repassword }` |
| POST / GET | `/login` | Returns access + refresh tokens (also sets httpOnly cookies). `GET` deprecated |
| POST | `/logout` | Blacklist the current access token (CSRF-checked) |
| POST | `/logout-all` | Revoke every token issued to this candidate up to now |
| POST | `/refresh` | Rotate tokens; blacklists the old refresh token (CSRF-checked). Reusing a rotated-away token more than 10 s later revokes every session |
| POST | `/forgot-password` | Request a password reset — stub, logged not emailed |
| POST | `/reset-password` | Reset password using a reset token from `/forgot-password` |
| GET | `/verify-email` | Verify email using a token issued on register — stub, logged not emailed |

All responses honor `Accept-Language: en` (default: Vietnamese) — see [Authentication](Authentication).

`POST /api/v2/auth/register` and `/login` exist and now call the exact same controller as v1 (no longer a separate buggy implementation — see [Architecture](Architecture#the-v1-vs-v2-auth-duplication--resolved)), just without the rest of v1's auth endpoints.

## Candidate — `/api/v1/candidate`

| Method | Path | Description |
|---|---|---|
| GET | `/:email` | Get profile by email (password field is stripped) |
| PUT | `/update` | Full update — self only (`req.user._id`, ignores any `_id` in the body) |
| PATCH | `/update` | Partial update — same self-only rule |
| DELETE | `/` | **Delete own account** and cascade-delete (hard delete, not soft) all CV section + application + profile documents. Self only, no confirmation step |
| POST | `/upload-cv` | Upload a PDF résumé (multer, max 5MB) |
| GET | `/cv-file` | Download own previously uploaded résumé |
| POST | `/parse-linkedin-export` | Parse a LinkedIn "Data export" ZIP (`Education.csv`/`Positions.csv`) into Education/Experience shapes — **stateless, nothing is persisted**, the frontend maps the result into its own create forms for review |
| POST | `/parse-cv-pdf` | Parse an existing PDF CV (max 5MB, memory only) → same Education/Experience shape + `extractedText`; best-effort heading/date-range heuristic (vi + en), **stateless** |
| GET | `/visits` | Own public-profile visit count + list (recorded via `POST /api/me/:identifier/visit`) |
| GET | `/visits/stats` | Visit stats: `?interval=day\|week\|month` (default `day`), inclusive local `from`/`to` (`YYYY-MM-DD`, default last 30 days), `?tz=` IANA zone (default `Asia/Ho_Chi_Minh`). Returns a zero-filled `series` (ISO weeks `YYYY-Www`), `countries`, `sources` (referrer hostname, `null` = direct/unknown) and `profiles` (`{ profileId, name, deleted, count }`, `null` = default link); ≤ 400 buckets |

## CV Sections + Application + Profile — all follow the same shape

Sections: `education`, `experience`, `award`, `certificate`, `project`, `reference`, `generalInformation` (mounted as `general-information` in the URL), `application`, `profile`.

| Method | Path | Description |
|---|---|---|
| GET | `/` | List all entries for the authenticated candidate (optional `?page=&limit=&sort=`) |
| POST | `/create` | Create entry — returns the created document (201) |
| PUT | `/update` | Update entry — ownership checked against the *existing* document's `candidateId`, soft-deleted documents excluded |
| DELETE | `/delete/:id` | **Soft**-delete by ID (sets `deletedAt`) — ownership checked |
| POST | `/restore/:id` | Restore a soft-deleted entry by ID |

`generalInformation` additionally has `PATCH /update` for partial updates, but no delete/restore route (single document per candidate). `profile`'s `GET /` synthesizes a default "Tổng hợp" (All) profile on first read if the candidate has none yet. `education` and `experience` also have `POST /bulk` (`{ items: [...] }`, up to 100, best-effort — each item validated/created independently; `data: { results, summary }`). `application` accepts `profileId` — must be one of the candidate's own non-deleted profiles (else 400); `null`/`''` unlinks.

Free-text fields (`description` on education/experience/award/certificate/project, `generalInformation.career`/`careerGoal`, `Candidate.introduction`) are `{ vi: string, en: string }` objects on create/update — see [Data Models](Data-Models).

## Public / misc

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/health` | none | Health check, exempt from rate limiting |
| GET | `/api/me/search` | none | Keyword search over public profiles that have a slug (`?q=` 2–100 chars, `page`/`limit` ≤ 100) — case-insensitive substring on desired position, skills, experience company/position/skills, education school/major. Returns `[{ slug, firstName, lastName, positionDesired }]` + `meta`, never email. Registered before `/api/me/:email`, so a slug literally `search` is shadowed |
| GET | `/api/me/:email` | none | Aggregated public profile (candidate + generalInformation + all CV sections). `:email` also accepts a candidate's vanity `slug`, checked first. Accepts `?lang=vi\|en` (resolves localized fields to a single string, default `vi`, falls back to whichever language has content) and `?profile=<id>` (filters sections to that CV profile — see [Architecture](Architecture#cv-profiles-and-the-public-profile-filter)). Returns not-found if the candidate has set `isPublic: false`. Soft-deleted entries are excluded. |
| GET | `/api/me/:identifier/download-pdf` | none | Public profile's ATS PDF (attachment). `?template=ats` only (anything else → 400), `?lang=`, `?profile=`. A private profile answers exactly like an unknown identifier. Rendered buffer cached in memory (1 h TTL, 50 entries, concurrent requests share one render); nothing written to disk |
| POST | `/api/me/:identifier/visit` | none | Records a visit (timestamp, IP, geo via `geoip-lite`) by vanity slug or email; unknown → 404. Optional body `referrer` (the SPA's `document.referrer`, stored as hostname only) and `profile` (the `?profile=` id shown, stored only if it's a non-deleted profile of that candidate) |
| GET | `/api/v1/download-pdf` | token via `?token=` query param | Export own CV. `?format=pdf\|json\|docx` (default `pdf`) — `json` returns the same aggregated data used to render the PDF, `docx` returns an editable Word document. `?template=classic\|modern\|ats` (default `classic`; `modern` applies to pdf + docx, `ats` is PDF-only; ignored for json). Also accepts `?lang=vi\|en`. |
| POST | `/api/v1/cv/ats-check` | Bearer/cookie | Renders your own CV in memory (`template`/`lang` default `ats`/`vi`), extracts its text and scores it against 10 ATS-safety checks; optional `jobDescription` body field adds a keyword-coverage report |
| GET | `/api-docs` | none | Swagger UI |
| GET | `/api-docs.json` | none | Raw OpenAPI spec |

## Example: register → login → create an education entry

```bash
curl -X POST https://nodejs-resume-api-ts.onrender.com/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"me@example.com","password":"MyPass123!","repassword":"MyPass123!"}'

TOKEN=$(curl -s -X POST https://nodejs-resume-api-ts.onrender.com/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"me@example.com","password":"MyPass123!"}' | jq -r .data.token)

curl -X POST https://nodejs-resume-api-ts.onrender.com/api/v1/education/create \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"_id":null,"school":"My University","major":"Computer Science","startDate":1600000000000,"endDate":1700000000000,"isCurrent":false,"description":{"vi":"Mô tả","en":"Description"}}'
```

This example authenticates with the `Authorization: Bearer` header, which never needs a CSRF token (CSRF only guards requests authenticating purely off the auth cookie) — see [Authentication](Authentication).

## Background

Chord Sheets allows users to assemble sets of chord charts and make musical adjustments for use during rehearsals or live performance.

A set may contain more than just song URLs. Users can customise:

- song order;
- section order, names, and deletion;
- chord values;
- chord positions;
- target transposition key;
- simplified or original chart selection.

The sharing service must therefore preserve a complete musical snapshot rather than merely send a list of links.

---

## Original Sharing Design

The original implementation provided two sharing mechanisms:

1. **Direct hash links**

   The entire sharing payload was encoded into the URL fragment.

   ```text
   /share#<encoded-payload>
   ```

2. **In-memory short links**

   A short URL pointed to an ID held in a Cloud Function’s in-memory `Map`.

   ```text
   /s/<short-id>
   ```

The recipient imported a set by decoding the URL payload or retrieving the short-link payload. Songs not available in the local cache could be re-scraped from their original source websites.

---

## Problems Identified

### Reliability

The in-memory short-link store was not durable.

A Cloud Function may restart, scale to multiple instances, or be redeployed. Since the short-link payload was stored only in process memory, a link could disappear even though its intended lifetime had not ended.

### Fidelity

The original importer could re-scrape songs from external websites. This meant that a recipient could receive a changed or unavailable chart if the upstream source changed, removed the page, or temporarily blocked scraping.

The Home-page and Session-page share controls also created different payloads. The Home-page control omitted state such as transposition and simplified-chart selection.

### Expiry

Neither approach gave every link a consistent seven-day lifetime.

Direct links had no expiry at all. The in-memory short-link store nominally used a TTL but could lose data much earlier due to process lifecycle events.

### Privacy and URL size

Direct hash links could become very long because the set data was embedded in the URL. The payload was encoded, not encrypted.

### Import ordering

When cached and uncached songs were handled differently during import, recipient order could diverge from the sender’s set order.

---

## Design Exploration

Several approaches were considered.

| Approach | Benefits | Rejected because |
| --- | --- | --- |
| Direct URL payload | No backend storage required | No reliable expiry, long URLs, exposed payload |
| In-memory short links | Clean URLs and simple implementation | Data lost on cold starts, redeploys, and multi-instance routing |
| Authenticated shares | Enables ownership and revocation | Requires accounts and management UI |
| Firestore-backed snapshots | Durable links, short URLs, expiry support, exact reconstruction | Requires Firestore configuration and lifecycle management |

The final approach uses Firestore-backed immutable snapshots.

---

## Final Design Decisions

### Sharing model

- Every new share link is backed by Firestore.
- Every link expires exactly seven days after creation.
- Anyone holding a valid link can import the shared set.
- No user account, ownership dashboard, revocation UI, or expiry extension workflow is included.
- Legacy direct-hash and in-memory links are retired.

### Set limit

A shared set may contain at most **15 songs**.

If a user tries to share a set with more than 15 entries, sharing is blocked before any backend record is created.

### Fidelity boundary

The snapshot preserves:

- set name;
- set order;
- complete base song data;
- custom sections;
- renamed, reordered, or deleted sections;
- changed chords;
- moved chord positions;
- transpose target;
- simplified/original chart choice;
- duplicate uses of the same source song as independent entries.

The snapshot does not preserve personal display preferences:

- column layout;
- font size;
- theme;
- initially selected song.

---

## Architecture

```text
Sender
  |
  | Build complete immutable snapshot
  v
React client
  |
  | POST /api/share
  v
Firebase Cloud Function
  |
  | Validate snapshot, apply rate limits, set expiry
  v
Cloud Firestore
  |
  | sharedSets/{shareId}
  |   └── songs/{orderedIndex}
  v
Recipient opens /s/{shareId}
  |
  | GET /api/share/{shareId}
  v
Firebase Cloud Function
  |
  | Validate expiry and retrieve ordered snapshot
  v
Recipient browser
  |
  | Cache songs locally and recreate the session
  v
Imported set
```

---

## Backend Implementation

### Firestore structure

Each shared set has a root document and an ordered `songs` subcollection.

```text
sharedSets/{shareId}
  v: 2
  name: string
  songCount: number
  createdAt: server timestamp
  expiresAt: timestamp

sharedSets/{shareId}/songs/{orderedIndex}
  index: number
  entry:
    entryId: string
    song: Song
    customSections?: Section[]
    customSimplifiedSections?: Section[]
    targetKey?: string
    simplified?: boolean
```

The `entryId` identifies an occurrence within a set. This matters when the same source song appears more than once, because every occurrence may have different edits, transpose state, or simplified selection.

### Share creation endpoint

```http
POST /api/share
Content-Type: application/json
```

Request body:

```json
{
  "snapshot": {
    "v": 2,
    "name": "Sunday Set",
    "songs": []
  }
}
```

Successful response:

```json
{
  "id": "generatedFirestoreDocumentId",
  "expiresAt": "2026-10-18T12:00:00.000Z"
}
```

The endpoint:

1. applies the existing IP rate limiter;
2. rejects oversized requests;
3. rejects malformed snapshots;
4. rejects sets above 15 songs;
5. writes the root document and ordered song snapshot documents;
6. returns the generated share ID and expiry timestamp.

### Share lookup endpoint

```http
GET /api/share/:id
```

Possible responses:

| HTTP status | Error code | Meaning |
| --- | --- | ---|
| `200` | — | Valid snapshot returned |
| `404` | `NOT_FOUND` | Unknown or invalid link |
| `410` | `EXPIRED` | Link has passed its expiry |
| `429` | `RATE_LIMITED` | Request limit reached |
| `500` | `SHARE_LOOKUP_FAILED` | Firestore/backend failure |

The API checks `expiresAt` on every lookup. Therefore, a link becomes inaccessible at the intended seven-day boundary even if Firestore’s background TTL cleanup has not run yet.

---

## Frontend Implementation

### Canonical snapshot creation

Both share controls use the same snapshot builder:

- Home-page set share button;
- Session-page `Share Setlist` button.

The shared builder:

1. verifies that the set is not empty;
2. verifies that the set has no more than 15 songs;
3. requires every song to have loaded successfully;
4. reads the complete local song snapshot from IndexedDB;
5. combines the song snapshot with set-specific edits and choices;
6. creates a versioned `SharedSetSnapshot`.

This prevents the two UI entry points from drifting in capability.

### Session-scoped musical state

Each session entry now stores its own musical state.

```ts
interface SessionSongItem {
  entryId?: string
  url: string
  targetKey?: string
  simplified?: boolean
  customSections?: Section[]
  customSimplifiedSections?: Section[]
}
```

This moves transposition and simplified-chart state out of global song preferences and into the session itself.

As a result:

- one set can use a song in `D`;
- another set can use the same song in `G`;
- both sets retain their own choice;
- duplicate entries in one set can remain independent.

Existing sessions are migrated lazily: entries without an `entryId` receive one when loaded.

### Share modal

The share modal now:

- creates a backend-backed link;
- displays the generated `/s/:id` URL;
- displays the expiry time;
- allows copying the link;
- removes the previous direct-hash and permanent-link options.

### Import flow

When a recipient opens a link:

1. the frontend requests the snapshot from `GET /api/share/:id`;
2. the application displays a dedicated expired-link page for `410 EXPIRED`;
3. every included song snapshot is written to the recipient’s local cache;
4. a new local session is created with the sender’s original set name;
5. session order, edits, transpose state, and simplified state are restored;
6. the recipient is redirected to the imported set.

No source website is scraped during shared-set import.

This is the key guarantee that allows a recipient to reproduce the sender’s set even when external chord websites have changed or become unavailable.

---

## Security Model

The service uses a capability-link model.

- Anyone holding a valid link can import the set.
- Set contents are not embedded in the URL.
- Browser clients do not read or write Firestore directly.
- Cloud Functions access Firestore through the Firebase Admin SDK.
- Firestore rules deny all direct browser access.

```text
allow read, write: if false;
```

This is appropriate because every sharing action is mediated by the backend API.

---

## Expiry and Retention

The backend creates expiry timestamps using:

```text
expiresAt = creation time + 7 days
```

Firestore TTL must be configured with:

| Setting | Value |
| --- | --- |
| Collection group | `sharedSets` |
| Timestamp field | `expiresAt` |
| Expiration offset | `0` |

The expiration offset must be zero because the application already calculates the seven-day expiry timestamp.

Firestore TTL cleanup runs asynchronously. The application does not depend on cleanup timing for access control because the API rejects expired links immediately.

---

## Deployment Requirements

### Firestore database

Create a Firestore database in Native/Standard mode for the `extract-format-lyrics` Firebase project.

### Firestore rules

Deploy the repository rules:

```bash
npx --yes firebase-tools@15.33.0 deploy \
  --only firestore:rules \
  --project extract-format-lyrics
```

### Full deployment

```bash
npx --yes firebase-tools@15.33.0 deploy \
  --only hosting,functions,firestore:rules \
  --project extract-format-lyrics
```

### GitHub Actions permissions

The service account stored in the GitHub Actions Firebase credential secret requires `Firebase Rules Admin`:

```text
roles/firebaserules.admin
```

This role is required because the Firebase CLI validates rules through the Firebase Rules API before publishing them.

---

## Testing

The implementation includes coverage for:

- valid snapshot construction;
- duplicate source songs with independent entry state;
- ordered import reconstruction;
- transposition state preservation;
- simplified/original selection preservation;
- custom section preservation;
- 15-song limit enforcement;
- malformed snapshot rejection;
- exact expiry-boundary behaviour.

The following checks passed during implementation:

```bash
npm test
npm run test:functions
npm run lint
npm run build
npm run build:functions
```

---

## Known Follow-up

Firestore TTL deletes the root `sharedSets/{shareId}` document. It does not automatically delete nested `songs` subcollection documents.

This does not affect the user-facing expiry guarantee because the API rejects expired links immediately. However, a cleanup mechanism should be added before treating TTL as complete physical storage cleanup.

Recommended follow-up:

1. Add a Firestore document-deletion trigger for:

   ```text
   sharedSets/{shareId}
   ```

2. Use the Firebase Admin SDK to recursively delete the associated `songs` subcollection.

This will ensure expired snapshots are removed completely rather than leaving orphaned song snapshot documents.
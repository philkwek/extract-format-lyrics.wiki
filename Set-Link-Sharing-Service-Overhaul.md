<html><head></head><body><p><span>Paste this directly into a GitHub Wiki page:</span></p><h1><span>Set Link Sharing Service</span></h1><blockquote><p><strong><span>Status:</span></strong><span> Implemented</span><br><strong><span>Expiry:</span></strong><span> Seven days per link</span><br><strong><span>Access model:</span></strong><span> Anyone with the link</span><br><strong><span>Storage:</span></strong><span> Cloud Firestore via Firebase Cloud Functions</span></p></blockquote><h2><span>Contents</span></h2><ul><li><a href="app://-/index.html#background"><span><span><span>Background</span></span></span></a></li><li><a href="app://-/index.html#original-sharing-design"><span><span><span>Original Sharing Design</span></span></span></a></li><li><a href="app://-/index.html#problems-identified"><span><span><span>Problems Identified</span></span></span></a></li><li><a href="app://-/index.html#design-exploration"><span><span><span>Design Exploration</span></span></span></a></li><li><a href="app://-/index.html#final-design-decisions"><span><span><span>Final Design Decisions</span></span></span></a></li><li><a href="app://-/index.html#architecture"><span><span><span>Architecture</span></span></span></a></li><li><a href="app://-/index.html#backend-implementation"><span><span><span>Backend Implementation</span></span></span></a></li><li><a href="app://-/index.html#frontend-implementation"><span><span><span>Frontend Implementation</span></span></span></a></li><li><a href="app://-/index.html#security-model"><span><span><span>Security Model</span></span></span></a></li><li><a href="app://-/index.html#expiry-and-retention"><span><span><span>Expiry and Retention</span></span></span></a></li><li><a href="app://-/index.html#deployment-requirements"><span><span><span>Deployment Requirements</span></span></span></a></li><li><a href="app://-/index.html#testing"><span><span><span>Testing</span></span></span></a></li><li><a href="app://-/index.html#known-follow-up"><span><span><span>Known Follow-up</span></span></span></a></li></ul><hr><h2><span>Background</span></h2><p><span>Chord Sheets allows users to assemble sets of chord charts and make musical adjustments for use during rehearsals or live performance.</span></p><p><span>A set may contain more than just song URLs. Users can customise:</span></p><ul><li><span>song order;</span></li><li><span>section order, names, and deletion;</span></li><li><span>chord values;</span></li><li><span>chord positions;</span></li><li><span>target transposition key;</span></li><li><span>simplified or original chart selection.</span></li></ul><p><span>The sharing service must therefore preserve a complete musical snapshot rather than merely send a list of links.</span></p><hr><h2><span>Original Sharing Design</span></h2><p><span>The original implementation provided two sharing mechanisms:</span></p><ol start="1"><li><p><strong><span>Direct hash links</span></strong></p><p><span>The entire sharing payload was encoded into the URL fragment.</span></p><pre dir="ltr"><code>/share#&lt;encoded-payload&gt;</code></pre></li><li><p><strong><span>In-memory short links</span></strong></p><p><span>A short URL pointed to an ID held in a Cloud Function’s in-memory </span><code dir="ltr">Map</code><span>.</span></p><pre dir="ltr"><code>/s/&lt;short-id&gt;</code></pre></li></ol><p><span>The recipient imported a set by decoding the URL payload or retrieving the short-link payload. Songs not available in the local cache could be re-scraped from their original source websites.</span></p><hr><h2><span>Problems Identified</span></h2><h3><span>Reliability</span></h3><p><span>The in-memory short-link store was not durable.</span></p><p><span>A Cloud Function may restart, scale to multiple instances, or be redeployed. Since the short-link payload was stored only in process memory, a link could disappear even though its intended lifetime had not ended.</span></p><h3><span>Fidelity</span></h3><p><span>The original importer could re-scrape songs from external websites. This meant that a recipient could receive a changed or unavailable chart if the upstream source changed, removed the page, or temporarily blocked scraping.</span></p><p><span>The Home-page and Session-page share controls also created different payloads. The Home-page control omitted state such as transposition and simplified-chart selection.</span></p><h3><span>Expiry</span></h3><p><span>Neither approach gave every link a consistent seven-day lifetime.</span></p><p><span>Direct links had no expiry at all. The in-memory short-link store nominally used a TTL but could lose data much earlier due to process lifecycle events.</span></p><h3><span>Privacy and URL size</span></h3><p><span>Direct hash links could become very long because the set data was embedded in the URL. The payload was encoded, not encrypted.</span></p><h3><span>Import ordering</span></h3><p><span>When cached and uncached songs were handled differently during import, recipient order could diverge from the sender’s set order.</span></p><hr><h2><span>Design Exploration</span></h2><p><span>Several approaches were considered.</span></p><div><div><div>
Approach | Benefits | Rejected because
-- | -- | --
Direct URL payload | No backend storage required | No reliable expiry, long URLs, exposed payload
In-memory short links | Clean URLs and simple implementation | Data lost on cold starts, redeploys, and multi-instance routing
Authenticated shares | Enables ownership and revocation | Requires accounts and management UI
Firestore-backed snapshots | Durable links, short URLs, expiry support, exact reconstruction | Requires Firestore configuration and lifecycle management

</div></div></div><p><span>The expiration offset must be zero because the application already calculates the seven-day expiry timestamp.</span></p><p><span>Firestore TTL cleanup runs asynchronously. The application does not depend on cleanup timing for access control because the API rejects expired links immediately.</span></p><hr><h2><span>Deployment Requirements</span></h2><h3><span>Firestore database</span></h3><p><span>Create a Firestore database in Native/Standard mode for the </span><code dir="ltr">extract-format-lyrics</code><span> Firebase project.</span></p><h3><span>Firestore rules</span></h3><p><span>Deploy the repository rules:</span></p><pre dir="ltr"><code>npx --yes firebase-tools@15.33.0 deploy \
  --only firestore:rules \
  --project extract-format-lyrics</code></pre><h3><span>Full deployment</span></h3><pre dir="ltr"><code>npx --yes firebase-tools@15.33.0 deploy \
  --only hosting,functions,firestore:rules \
  --project extract-format-lyrics</code></pre><h3><span>GitHub Actions permissions</span></h3><p><span>The service account stored in the GitHub Actions Firebase credential secret requires </span><code dir="ltr">Firebase Rules Admin</code><span>:</span></p><pre dir="ltr"><code>roles/firebaserules.admin</code></pre><p><span>This role is required because the Firebase CLI validates rules through the Firebase Rules API before publishing them.</span></p><hr><h2><span>Testing</span></h2><p><span>The implementation includes coverage for:</span></p><ul><li><span>valid snapshot construction;</span></li><li><span>duplicate source songs with independent entry state;</span></li><li><span>ordered import reconstruction;</span></li><li><span>transposition state preservation;</span></li><li><span>simplified/original selection preservation;</span></li><li><span>custom section preservation;</span></li><li><span>15-song limit enforcement;</span></li><li><span>malformed snapshot rejection;</span></li><li><span>exact expiry-boundary behaviour.</span></li></ul><p><span>The following checks passed during implementation:</span></p><pre dir="ltr"><code>npm test
npm run test:functions
npm run lint
npm run build
npm run build:functions</code></pre><hr><h2><span>Known Follow-up</span></h2><p><span>Firestore TTL deletes the root </span><code dir="ltr">sharedSets/{shareId}</code><span> document. It does not automatically delete nested </span><code dir="ltr">songs</code><span> subcollection documents.</span></p><p><span>This does not affect the user-facing expiry guarantee because the API rejects expired links immediately. However, a cleanup mechanism should be added before treating TTL as complete physical storage cleanup.</span></p><p><span>Recommended follow-up:</span></p><ol start="1"><li><p><span>Add a Firestore document-deletion trigger for:</span></p><pre dir="ltr"><code>sharedSets/{shareId}</code></pre></li><li><p><span>Use the Firebase Admin SDK to recursively delete the associated </span><code dir="ltr">songs</code><span> subcollection.</span></p></li></ol><p><span>This will ensure expired snapshots are removed completely rather than leaving orphaned song snapshot documents.</span></p></body></html>Paste this directly into a GitHub Wiki page:

# Set Link Sharing Service

> **Status:** Implemented  
> **Expiry:** Seven days per link  
> **Access model:** Anyone with the link  
> **Storage:** Cloud Firestore via Firebase Cloud Functions

## Contents

- [[Background](app://-/index.html#background)](#background)
- [[Original Sharing Design](app://-/index.html#original-sharing-design)](#original-sharing-design)
- [[Problems Identified](app://-/index.html#problems-identified)](#problems-identified)
- [[Design Exploration](app://-/index.html#design-exploration)](#design-exploration)
- [[Final Design Decisions](app://-/index.html#final-design-decisions)](#final-design-decisions)
- [[Architecture](app://-/index.html#architecture)](#architecture)
- [[Backend Implementation](app://-/index.html#backend-implementation)](#backend-implementation)
- [[Frontend Implementation](app://-/index.html#frontend-implementation)](#frontend-implementation)
- [[Security Model](app://-/index.html#security-model)](#security-model)
- [[Expiry and Retention](app://-/index.html#expiry-and-retention)](#expiry-and-retention)
- [[Deployment Requirements](app://-/index.html#deployment-requirements)](#deployment-requirements)
- [[Testing](app://-/index.html#testing)](#testing)
- [[Known Follow-up](app://-/index.html#known-follow-up)](#known-follow-up)

---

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
# 2026-12-26 - Profile/home builder (D42)

Status: design settled (owner-approved 2026-12-26); sliced into #139-#146; S1 (#139) implemented (lexicons, payload contract, scopes, tests, docs), S2 (#140) implemented (server home read/write/delete, delete scope, profile copy fan-out, precedence flip, fake-space + fixtures, tests, docs), S3 (#141) implemented (home view model/page, mutual entry links, `/dev/home` preview + gallery + design manifest, e2e + screenshots, docs) and S4 (#142) implemented (`/profile/home` builder route + `HomeEditor` + pure parser with tests/e2e, `/profile` Your home card, dev previews/gallery/design manifest/screenshot specs, docs) and S5 (#143) implemented (profile editing in the builder: `putProfile` avatar keep/remove/replace, `ProfileEditor.astro` + `profile-edit-view.ts` parser/view model, `/profile/home` `intent=profile`, avatar cache invalidation on save, mutual own-space identity read, `e2e/19-profile-edit.spec.ts`, dev previews/gallery, docs).
Settled decision: `docs/decisions/profile-home.md` (D42). Working brief (scratch):
`chatmo-ws/DESIGN-profile-home-builder-2026-12-26.md`.

Owner direction (2026-12-26): a profile/home builder for chatmo - a member
customizes a home page mutuals see when they open their profile (MySpace-style
home page, phone-sized); a new record, not a `space.chatmo.profile` payload
extension; v1 in sync with the chatmo theme; profile editing (text and
pictures) in scope; chatmo-only (a sister app / framework is out of scope).

## Outcome

- New record `space.chatmo.home` (`literal:self`) in the member's own personal
  space: `updatedAt`, `payload` (maxLength 12000), optional `banner` and
  `photos` (<= 4) blobs (jpeg/png/webp/octet-stream, 10 MiB). Payload v1:
  `theme?: "chatmo"`, `headline` (64 g / 256 B), `status` (64 / 256),
  `description` (256 / 2560), `links[]` (<= 6; `title` 40 / 320, `url` https
  <= 512 B), `photosAlt[]` (<= 4 x 300 / 1000). Encoded JSON cap 8900 B.
  Vocabulary follows `app.bsky.actor.profile` / `app.bsky.actor.link` where
  they overlap (checked 2026-12-26, `@atproto/api` 0.34.2); the public record
  itself is not reused.
- Read from the owner's repo only, owner or verified mutual, else 404; never
  copied into friends' spaces; absent home -> default identity view.
- Theme: chatmo theme only (tokens + system light/dark); `theme` field kept
  optional for later theme settings.
- Routes: view `GET /home/<actor>`, edit `GET/POST /profile/home` from the hub;
  entry links from friends rows, comment authors, thread header and story card
  author label. Server-rendered forms, no client framework (D37/D40).
- Profile editing (`space.chatmo.profile`: displayName, bio, avatar) in scope;
  precedence flips to chatmo-first: a set space profile wins over the public
  Bluesky displayName/avatar on chatmo surfaces (amends #76), bio always from
  the space profile; profile save fans the copy out to verified friends.
- Scopes: `space.chatmo.community` collections += `space.chatmo.home`;
  `SPACE_SCOPES` += self `collection=space.chatmo.home` create/update (delete
  if reset uses it). Publish `home.json` + updated `community.json` before
  deploy; existing sessions re-consent.
- Naming: identifiers use `home`; `station` reserved as brand/codename for a
  later customization layer or sister app.

## Slices

- **S1 (#139)** lexicons (`home.json`, `community.json` collections),
  `pnpm lex:build`, `shared/payload.ts` home kind + limits + 8900 B cap,
  `SPACE_SCOPES` + config tests, docs (trust/development/records/concepts).
- **S2 (#140)** `SpaceView`/`space.ts`: `getHome`, `putHome`, `deleteHome`,
  mutual gate, blob handling, profile copy fan-out; `mergePublicProfile`
  precedence flip; fake-space + fixtures; unit/protocol tests.
- **S3 (#141)** `src/server/views/home-view.ts`; `src/pages/home/[actor].astro`;
  entry links (friends, comment authors, thread header, story card);
  `/dev/home` + gallery + design manifest; e2e + screenshots.
- **S4 (#142)** builder `GET/POST /profile/home`: parser/view model,
  `HomeEditor.astro`, fields + uploads, reset; `/profile` hub preview + entry;
  e2e + tests.
- **S5 (#143)** profile editor (`ProfileEditor.astro` + `profile-edit-view.ts`)
  in the builder wired to `putProfile` (avatar keep/remove/replace);
  precedence copy/tests; e2e; docs (design/profile.md, friends.md).

## Owner gates

1. Publish `lexicons/space/chatmo/home.json` and the updated
   `lexicons/space/chatmo/community.json` (`goat lex publish --update`) before
   deploying the scope change; re-consent follows. Done 2026-12-26 evening:
   `home` and the updated `community` published with `goat lex publish --update`;
   all eighteen schemas green.
2. Roadmap notes are issues #144 (chatmo theme settings), #145 (chatmo settings
   page), #146 (chatmo profile page/mechanism) - P2-later.

## Checks per slice

`nix develop -c pnpm check`; `nix develop -c pnpm test` (unit + protocol +
node); `nix develop -c pnpm e2e` (`TMPDIR=/tmp`) for UI slices;
`node scripts/check-doc-links.mjs`; `pnpm design:check` when the manifest or
tokens change; screenshot baselines refreshed from the Linux CI artifact.

## Notes

- `docs/trust.md`, `docs/development.md` (schema count 17 -> 18),
  `docs/decisions/records.md` D14 table, `docs/concepts.md`, `docs/design/*`
  and `docs/shape.md` are updated in the slice that changes them.
- Native parity is a separate follow-up issue after the web slices land (D38).
- A framework for other spaces apps ("station") is out of scope; the record
  schema is kept app-neutral where it costs nothing.

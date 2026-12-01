# lego-finder

The plan, the decisions and the scope live in `README.md`.

## Tracker

- GitHub issues on `adnil90/lego-finder`. Every change starts from an issue.
- Milestones, in order: Search → Prices from every adapter → Basket and wizard. A milestone's issues come
  before the next milestone's.
- How a source is read is settled by its discovery issue; findings go on that issue as a comment, and its
  adapter follows them.

## Commands

None yet. The skeleton issue adds the full gate here — build order (`packages/shared` first), typecheck,
lint, format check, tests.

## Sources

- Adapter tests run against saved responses under the adapter's fixtures, never against a live site.
- Fixtures hold only the parts of a saved response the adapter reads, with nothing added or altered, and never
  cookies, session tokens or personal data.

## Specifications

No local copies. RFC 9309 (robots.txt) is read at https://www.rfc-editor.org/rfc/rfc9309.

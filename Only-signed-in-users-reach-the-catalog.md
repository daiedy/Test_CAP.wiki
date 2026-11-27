
# Only signed-in users reach the catalog

| Key | Value |
|---|---|
| Summary | Every request to the catalog, including reading and the service description, needs a signed-in user. |
| Tags | access, authentication |
| Id | `BR-ACCESS-001` |
| Status | active |
| Since | 2026-09-16 |
| Code | `srv/catalog-service.cds` |
| Messages | - |
| Elements | - |
| Sources | [docs/decisions/ADR-0013-catalog-authorization.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0013-catalog-authorization.md), [docs/features/catalog-authorization/SUMMARY.md](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/catalog-authorization/SUMMARY.md) |


## Rule

Nobody reads the catalog without signing in. This holds for every request: the product list, a single product, the lists of categories and subcategories, and the service description that applications fetch first.

## Why

The catalog is an internal tool, not a public shop window. Requiring a sign-in on the whole service, instead of protecting entity by entity, leaves no corner that a new entity could forget to close. See also [The catalog is open to signed-in users with a viewer or editor role](The-catalog-is-open-to-signed-in-users-with-a-viewer-or-editor-role).

## Where it fires

- Any request without credentials is answered with HTTP 401 and a request to sign in; no page or API call shows data before that.
- In the browser the sign-in prompt appears when the application opens. In the development setup the users `alice`, `bob` and `viewer` sign in with an empty password.
- A signed-in user who lacks the role for an action is a different case; see [Viewers read, editors change](Viewers-read-editors-change).

## History

| Date | Change | Source |
|---|---|---|
| 2026-09-16 | Introduced: the whole service requires an authenticated user, the service description included. | [catalog-authorization](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/features/catalog-authorization/SUMMARY.md), [ADR-0013](https://github.com/daiedy/Test_CAP/blob/e027f9adb0a21347b5886bfe01dbbdf2d336eb3d/docs/decisions/ADR-0013-catalog-authorization.md) |

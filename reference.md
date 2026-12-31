# Reference
## Auth
<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_jwks</a>() -> JwksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the platform's JWT signing public key in RFC 7517 JWKS format. Use it with any JWKS-aware JWT library to verify `inv_*` invite tokens, `st_*` scoped tokens, and other platform-signed tokens locally, without calling back to the API for each verification. The response carries a one-hour `Cache-Control`, so cache it and re-fetch roughly hourly rather than on every verification. The `kid` value changes when the key rotates; re-fetch this document whenever you encounter a token signed with an unknown `kid`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_jwks()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_access_log</a>(...) -> ReadAccessLogPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of per-subject PHI read-access rows: who read which subject's PHI, when, against which resource, and whether any sensitive value was actually revealed in plaintext. Metadata only — never the PHI itself. Rows exist only where read-access logging is enabled. Provide at least one query axis: a subject (`subjectType` + `subjectId`) within a `contextId` for the primary accounting query; `resourceType` + `resourceId` within a `contextId` for 'who read this resource' (both are required for that axis: rows are keyed by the pair, so `resourceId` alone matches nothing); `callerKeyId` for 'what did this credential read' (account-wide forensic); or `contextId` alone to enumerate a whole context. `from`/`to` bound the time window. Results are scoped to your account, derived from your token — never from input. Requires the `access-log:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_access_log(
    subject_type="user",
    subject_id="user_abc123",
    context_id="ctx_intake",
    action="read",
    caller_key_id="key_abc123",
    resource_type="intake_form",
    resource_id="rec_456",
    acting_via_kind="mcp-connector",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subject_type:** `typing.Optional[str]` — Kind of subject to account for: `user`, or any ownership namespace registered in the app context, such as `org`, `client` or `team`. A subject kind is your data, not a fixed list.
    
</dd>
</dl>

<dl>
<dd>

**subject_id:** `typing.Optional[str]` — Identifier of the data subject whose read history to return — the primary accounting-of-disclosures axis. Must be supplied together with `subjectType` (and a `contextId`).
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Restrict results to a single app context (the data-partition axis). Required for a subject or record query.
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Start of the time window (ISO-8601 UTC, inclusive).
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — End of the time window (ISO-8601 UTC, exclusive; defaults to now).
    
</dd>
</dl>

<dl>
<dd>

**action:** `typing.Optional[str]` — Restrict to a single action: `read`, `list`, `lookup`, `search`, `rag`, `export`, or `aggregate`.
    
</dd>
</dl>

<dl>
<dd>

**caller_key_id:** `typing.Optional[str]` — Forensic axis — restrict to reads performed by a single credential (the API key / scoped token key id that made the call).
    
</dd>
</dl>

<dl>
<dd>

**resource_type:** `typing.Optional[str]` — The accessed resource's type: a record schema type name, or one of `document`, `folder`, `entities` or `users`. Required together with `resourceId` for the per-resource axis; with another axis it filters the page.
    
</dd>
</dl>

<dl>
<dd>

**resource_id:** `typing.Optional[str]` — Forensic axis — restrict to reads of a single accessed resource (a record, document, entity, user or folder id). Pass the matching `resourceType` with it: the per-resource axis is keyed by the pair.
    
</dd>
</dl>

<dl>
<dd>

**revealed_sensitive:** `typing.Optional[bool]` — If true, return only reads that actually revealed a sensitive value in plaintext.
    
</dd>
</dl>

<dl>
<dd>

**acting_via_kind:** `typing.Optional[str]` — Return only reads made through this kind of execution: `agent-run`, `script`, `mcp-connector` (a session of one of your hosted MCP connectors) or `migration-run` (a migration). Like the other filters, it can make a page shorter than `limit`; keep paging until `nextCursor` is null.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Opaque cursor from a previous page's `nextCursor`; pass it back to fetch the next page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of rows to return per page (1–500; defaults to 200).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">list_scoped_keys</a>() -> ScopedKeyPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists your scoped API keys (`ssk_*`) in your credential's own environment — a live key lists live keys, a test key lists test keys. A credential confined to one app context sees only that context's keys. Revoked keys are excluded. Requires the `keys:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.list_scoped_keys()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">create_scoped_key</a>(...) -> ScopedKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a scoped API key (an `ssk_*` secret) that inherits its permissions from an existing access profile in your account. The call is idempotent on the combination of tenant, context, user, and key name: re-issuing the same request returns the existing key WITHOUT re-disclosing its raw secret. The raw key is returned ONLY in this response — store it securely, as it cannot be retrieved again. Requires the `keys:c` scope. If you use a scoped credential, `keys:c` alone is not sufficient: because the minted key is durably bound to the profile you name, the profile's effective scopes may not exceed your own, and you may only mint against a profile whose `identityOverrides` values your own identity holds. Minting a key bound to your OWN principal needs nothing further; minting one bound to a DIFFERENT principal additionally requires the `delegate-mint` capability (`granted_capabilities`) on your credential — without it the request is refused. A root API key (`sk_`) is exempt from all three bounds. The profile you name must be `active` AND the user you name must not be `SUSPENDED`: either is refused with `409`, and no root exemption applies to that. Both refusals stop ISSUANCE only. Suspending the profile or the user additionally stops credentials already bound to it, within about five minutes. A `PENDING` user is fine.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.create_scoped_key(
    key_name="research-bot production",
    tenant_id="ten_live_xxx",
    context_id="myapp",
    user_id="alice-001",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key_name:** `str` — A human-readable name for the key, used to identify and disambiguate multiple keys for the same user. Maximum 100 characters; it must not have leading or trailing whitespace.
    
</dd>
</dl>

<dl>
<dd>

**tenant_id:** `str` — The tenant the key will operate on. Must be your live tenant ID or your test tenant ID; an ID outside your account returns a uniform `404 not found` (no distinction is made between a missing and an out-of-account tenant).
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `str` — The app context within the tenant. Must reference an app context that already exists (create one via `POST /v1/app-contexts`).
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `str` — The user the key binds to. May be a `HUMAN` or a `SERVICE` user (a service user is the typical agent or bot case). An access profile must already exist for this context and user — the key references that profile; it does not create one. Naming your own principal needs nothing further; naming any OTHER principal additionally requires the `delegate-mint` capability on your credential, or a root API key.
    
</dd>
</dl>

<dl>
<dd>

**label:** `typing.Optional[str]` — Optional display label surfaced through `/v1/ping` as `principalLabel`. The MCP `current_identity` tool uses it to show "signed in as ..." hints to end users (e.g. "Claude Desktop — clinical-notes RO"). Distinct from `keyName`, which is your own identifier for the key. Maximum 80 characters; if present, it must not have leading or trailing whitespace.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_scoped_key</a>(...) -> ScopedKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the metadata for a single scoped API key. The raw secret is NOT included — it is only ever returned once, when the key is first created. Requires the `keys:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_scoped_key(
    key_id="keyId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key_id:** `str` — The key's `keyId`, as returned when the key was created.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">revoke_scoped_key</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revokes a scoped API key. Its status changes to `revoked` and it stops working within about 5 minutes, the maximum time authorization is cached. Revocation is permanent. Requires the `keys:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.revoke_scoped_key(
    key_id="keyId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key_id:** `str` — The key's `keyId`, as returned when the key was created.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_admin_logs</a>(...) -> AdminLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns recent API call logs for your account. Each entry represents one API request; request and response bodies are never logged. The window from `startTime` to `endTime` may span at most 7 days (a longer one is refused with a 400), and a tenant may have at most 2 log searches in progress at a time, counted separately for live and test, (a third is refused with a 429 and a `Retry-After` header, and while that limit cannot be checked a search answers 503 and runs nothing). A search that does not finish in time is stopped and answers 400 with `errorCode` `LOG_SEARCH_TIMED_OUT`: narrow the window or add a filter. `startTime` and `endTime` must be ISO-8601 UTC (e.g. `2025-01-15T09:00:00Z`); `endTime` defaults to now. Filter by resource, method, key id, or context id, or set `errorsOnly` to see only failures. Results are scoped to your account, derived from your token — never from input. Requires the `logs:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_admin_logs(
    start_time="startTime",
    resource="documents",
    method="POST",
    key_id="key_abc123",
    context_id="ctx_intake",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start_time:** `str` — Start of the time window (ISO-8601 UTC).
    
</dd>
</dl>

<dl>
<dd>

**end_time:** `typing.Optional[str]` — End of the time window (ISO-8601 UTC; defaults to now).
    
</dd>
</dl>

<dl>
<dd>

**resource:** `typing.Optional[str]` — Filter by resource type. One of `documents`, `records`, `search`, `schemas`, `folders`, `entities`, `namespaces`, `users`, `usage`, `auth`, `models`, `ping`, `issuers`, `rag`, `chat`, `ask`, `erasure-requests`, `export`, `scripts`, `triggers`, `agents`, `runs`, or `connectors`. `trigger-failures` is not accepted: `GET /v1/trigger-failures` rows are logged under `triggers`, not a separate resource name.
    
</dd>
</dl>

<dl>
<dd>

**method:** `typing.Optional[str]` — Filter by HTTP method (`GET`, `POST`, `PUT`, `PATCH`, or `DELETE`).
    
</dd>
</dl>

<dl>
<dd>

**key_id:** `typing.Optional[str]` — Filter by API key id to inspect a specific credential's traffic.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Filter by app context id to inspect a specific context's traffic.
    
</dd>
</dl>

<dl>
<dd>

**errors_only:** `typing.Optional[bool]` — If true, return only requests with a status of 400 or higher.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of log entries to return (1–500; defaults to 200). There is no cursor. A credential confined to one app context sees only that context's entries.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">list_access_profiles</a>(...) -> AccessProfilePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the access profiles assigned within the given app context — in effect, who has access to this context and with what scopes. Each profile binds a principal to either a set of inline scopes or a referenced role. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.list_access_profiles(
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` — Your identifier for the app context.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` value returned by the previous page to fetch the next page; omit it to start from the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of results to return per page. Must be between 1 and 100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">create_access_profile</a>(...) -> AccessProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new access profile under the given app context. This call is idempotent by `principalId`: if a profile with the same `principalId` already exists, the existing profile is returned (with status 200) instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing profile was returned) tells the two apart. To overwrite an existing profile's `scopes`/`roleIds`, `identityOverrides`, `assumable`, and `status` instead of returning it unchanged, set `?upsert=true` (this also requires the `profiles:u` scope, and applies the same `identityOverrides` bounds the update endpoint documents — a scoped credential may not repoint or clear an identity value it does not itself hold). The `principalId` must name a principal that already exists: a `usr_` principal must be a live user in your tenant, so create the user before granting it a profile. A `usr_` id that names no such user is rejected, and no profile is created. `key_` principals are not checked this way. You must provide exactly one of `scopes` (an inline list of scopes) or `roleIds` (references to one or more roles); supplying both, or neither, is rejected. `identityOverrides` is keyed by ownership namespace in `scope:<namespace>` form — `scope:org` and `scope:client` for the reserved namespaces, or any namespace you have registered — and may name at most two; any other key (including the account identifier or `userId`) is rejected. If you use a scoped credential, the profile's effective scopes may not exceed your own; a root API key (`sk_`) is exempt. Requires the `profiles:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.create_access_profile(
    context_id="contextId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `AccessProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a profile with the same `principalId` already exists its grant source (`scopes` or `roleIds`), `identityOverrides`, `assumable`, and `status` are updated to the submitted values instead of being returned unchanged. Defaults to `false`. Requires the `profiles:u` scope in addition to `profiles:c`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">list_app_contexts</a>(...) -> AppContextPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of the app contexts in your account. Each app context is a namespace that groups the access profiles and roles for one of your applications. Requires the `app-contexts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.list_app_contexts()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` value returned by the previous page to fetch the next page; omit it to start from the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of results to return per page. Must be between 1 and 100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">create_app_context</a>(...) -> AppContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new app context. This call is idempotent by `contextId`: if an app context with the same `contextId` already exists, the existing app context is returned (with status 200) instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing context was returned) tells the two apart. Fields applied when the context is created: `name` (required), `description`, `companyName`; `readAccessLogDefault` (the PHI read-access-logging context default); the per-principal metering trio (`meteringAxis`, `principalBurstLimit`, `principalUsageCap`, which only take effect for an account with the corresponding feature enabled); `identityProjectionClaims` (requires the platform provisioning capability; see its own field description); `allowSelfErasure` and `selfErasureGraceDays` (end-user account deletion; they also require the provisioning capability); `excludeUntypedFromPersonExport` (person-level exports; the same provisioning requirement); `allowSelfExport`, `selfExportMasksSensitive`, `selfExportReadyEmail`, and `selfExportReadyEmailOptional` (exports people run of their own data; the same provisioning requirement); and `recoveryWindowDays` (how long replaced and deleted copies are kept). An omitted (or null) field is left unset (for `readAccessLogDefault`, no context default: read-access logging is then off unless a schema turns it on). When an existing context is returned, none of the submitted fields are applied and a value that differs from the stored one is not an error: the response shows the stored values. (Sending `identityProjectionClaims` without the provisioning capability is refused either way.) To apply the submitted fields to an existing context instead, set `?upsert=true`, which then also requires the `app-contexts:u` scope. The reserved `contextId` value `vectros-admin` cannot be created through this endpoint; it is provisioned automatically for your account. Requires the `app-contexts:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.create_app_context()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AppContextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if an app context with the same `contextId` already exists, each submitted field (`name`, `description`, `companyName`, `readAccessLogDefault`, `meteringAxis`, `principalBurstLimit`, `principalUsageCap`, `identityProjectionClaims`, `allowSelfErasure`, `selfErasureGraceDays`, `excludeUntypedFromPersonExport`, `allowSelfExport`, `selfExportMasksSensitive`, `selfExportReadyEmail`, `selfExportReadyEmailOptional`, and `recoveryWindowDays`) is applied to it instead of the context being returned unchanged; an omitted (or null) field keeps its existing value. When no such context exists the context is created as without this parameter. Defaults to `false`. When the context already exists, requires the `app-contexts:u` scope in addition to `app-contexts:c`, and a credential confined to one app context may apply it only to that context.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">list_roles</a>(...) -> RolePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the roles defined under the given app context. A role is a reusable, named bundle of scopes that access profiles can reference instead of listing scopes inline. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.list_roles(
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` — Your identifier for the app context.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` value returned by the previous page to fetch the next page; omit it to start from the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of results to return per page. Must be between 1 and 100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">create_role</a>(...) -> RoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new role under the given app context. This call is idempotent by `roleId`: if a role with the same `roleId` already exists, the existing role is returned (with status 200) instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing role was returned) tells the two apart. To overwrite an existing role's `name`/`description`/`scopes`/`assumable` instead of returning it unchanged, set `?upsert=true` (this also requires the `profiles:u` scope). If you use a scoped credential, the role's scopes may not exceed your own; a root API key (`sk_`) is exempt. Requires the `profiles:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.create_role(
    context_id="contextId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `RoleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a role with the same `roleId` already exists its `name`, `description`, `scopes`, and `assumable` are updated to the submitted values instead of being returned unchanged; an omitted field keeps its existing value. Defaults to `false`. Requires the `profiles:u` scope in addition to `profiles:c`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_access_profile</a>(...) -> AccessProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single access profile by its `principalId` within the given app context. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_access_profile(
    context_id="contextId",
    principal_id="principalId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**principal_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">update_access_profile</a>(...) -> AccessProfileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an access profile. This is a partial update: any field you omit (or send as null) keeps its existing value. A profile must reference either inline `scopes` or `roleIds`, never both — so setting `scopes` clears any `roleIds`, and setting `roleIds` clears any inline `scopes`. The `contextId` and `principalId` are immutable. Status changes (for example active to suspended) take effect within about five minutes for scoped API keys; a scoped token already issued keeps working until it expires. If you use a scoped credential, the profile's effective scopes may not exceed your own, and its `identityOverrides` are bounded twice: you may only set a value your own identity holds, and you may only change or clear a value the profile already holds if that value is yours as well. Repointing or clearing another principal's established identity therefore returns 403. A root API key (`sk_`) is exempt. If you set `roleIds`, each must name a role that already exists in this context. Requires the `profiles:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.update_access_profile(
    context_id="contextId",
    principal_id_="principalId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**principal_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `AccessProfileRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">delete_access_profile</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an access profile. Within about five minutes (the access-profile cache lifetime), token minting for this principal in this context will be denied. If you use a scoped credential and the profile carries `identityOverrides`, you may only delete it when you hold those values yourself — deleting a profile removes its identity, so the same bound applies as when clearing it. A profile with no `identityOverrides` is unaffected, and a root API key (`sk_`) is exempt. Requires the `profiles:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.delete_access_profile(
    context_id="contextId",
    principal_id="principalId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**principal_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_app_context</a>(...) -> AppContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single app context by its `contextId`. Requires the `app-contexts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_app_context(
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` — Your identifier for the app context.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">update_app_context</a>(...) -> AppContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an app context. This is a partial update: any field you omit (or send as null) keeps its existing value. The `contextId` is immutable and is taken from the URL path, so any `contextId` in the request body is ignored. Patchable fields: `name`, `description`, `companyName`; the per-principal metering trio (`meteringAxis`, `principalBurstLimit`, `principalUsageCap` — only takes effect for an account with the corresponding feature enabled); `readAccessLogDefault` (the PHI read-access-logging context default); `identityProjectionClaims` (requires the platform provisioning capability on top of the ordinary scope below — see its own field description); `allowSelfErasure` and `selfErasureGraceDays` (end-user account deletion; the same provisioning requirement); `excludeUntypedFromPersonExport` (person-level exports; the same provisioning requirement when the value changes); `allowSelfExport`, `selfExportMasksSensitive`, `selfExportReadyEmail`, and `selfExportReadyEmailOptional` (exports people run of their own data; the same provisioning requirement when a value changes); and `recoveryWindowDays` (how long replaced and deleted copies are kept). Requires the `app-contexts:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.update_app_context(
    context_id_="contextId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppContextRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">delete_app_context</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes an app context and everything in it — every record, document, folder, schema, role, access profile, and trusted-issuer registration belonging to the context. This is irreversible. If users signed in through an issuer registered in the context, its issuerId is retired. Only the same provider can register it again: the same issuer, jwksUri, audience and subClaim. Each user must then be invited again to regain access. The deletion runs asynchronously: the call returns 202 immediately and the context's data drains in the background. Poll the context's `status` field to observe when the teardown completes (`purging` while draining, then `deleted`). To guard against accidental deletion, you must echo the contextId back in the `confirm` query parameter (`?confirm={contextId}`). The reserved `default` and `vectros-admin` contexts cannot be deleted. This operation requires a root API key (one beginning with `sk_`): no scoped credential, not even one with full wildcard (`*`) scope, can trigger this teardown.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.delete_app_context(
    context_id="contextId",
    confirm="confirm",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**confirm:** `str` — Confirmation token. Must exactly equal the contextId being deleted; the request is rejected with 400 otherwise. This guards against accidental, irreversible deletion.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_role</a>(...) -> RoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single role by its `roleId` within the given app context. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_role(
    context_id="contextId",
    role_id="roleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**role_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">update_role</a>(...) -> RoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a role. This is a partial update: any field you omit (or send as null) keeps its existing value. The `roleId` and `contextId` are immutable. Scope changes take effect for access profiles that reference this role within about five minutes. If you use a scoped credential, the role's scopes may not exceed your own; a root API key (`sk_`) is exempt. Requires the `profiles:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.update_role(
    context_id="contextId",
    role_id_="roleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**role_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `RoleRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">delete_role</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a role. A role that is still referenced by an access profile, a trigger rule, or an issuer's `selfSignupPolicies` in this app context cannot be deleted: the request is rejected with 409. Reassign or delete those references first, then retry. Requires the `profiles:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.delete_role(
    context_id="contextId",
    role_id="roleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**role_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_access_profile_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (create, update, and delete events) for an access profile, most recent first. Version history is always recorded for every access profile; there is no setting to turn it off. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_access_profile_versions(
    context_id="contextId",
    principal_id="principalId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**principal_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` value returned by the previous page to fetch the next page; omit it to start from the most recent versions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_app_context_deletion_certificate</a>(...) -> DeletionCertificate</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the certificate issued when this app context's deletion completed: identifiers, times and counts only, with a fingerprint you can recompute. Available to your account's root key. A context id that was deleted and later re-created returns the certificate of its most recent completed deletion.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_app_context_deletion_certificate(
    context_id="contextId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_role_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (create, update, and delete events) for a role, newest first. Version history is always recorded for every role; there is no setting to turn it off. Results are paginated. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_role_versions(
    context_id="myapp",
    role_id="roleId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` — Your identifier for the app context.
    
</dd>
</dl>

<dl>
<dd>

**role_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` value returned by the previous page to fetch the next page; omit it to start from the most recent versions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_usage</a>(...) -> UsageReportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns full usage detail for the requested calendar month, broken down by category (such as search, documents, records and script execution time) with per-category credit estimates and a split between your live and test environments. Defaults to the current month when `year` and `month` are omitted. Requires the `billing:r` scope on scoped tokens; API keys always have access. **A token confined to a single app context sees only that context's usage**: totals, the environment split, and the `contexts` breakdown narrow to it, and the environment your context is not bound to is omitted (`null`), not zeroed. Only a token with cross-context reach sees your full account-wide totals. Two exceptions to the narrowing, since they have no per-context breakdown to narrow to: `reads.calls.used`/`reads.dataOut.bytes` (metered per account, not per context) read as `0` for a confined token rather than a narrowed figure — the corresponding overage-credit charge fields narrow correctly; and `credits.limit` stays your whole plan's ceiling, so `credits.remaining` may overstate the account's true remaining room (`credits.admissionLimit`, `credits.includedCredits` and `credits.overage` are not reported to a confined token). The `execution` section narrows correctly for a confined token, like the other per-context charge fields — but note its credits carry sub-credit remainders forward across your whole account for the period, so compare `execution.creditsMilli` against your account-wide figure rather than recomputing it from one context's `billableMillis`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_usage(
    context_id="default",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**year:** `typing.Optional[int]` — Calendar year (for example, 2026). Defaults to the current year.
    
</dd>
</dl>

<dl>
<dd>

**month:** `typing.Optional[int]` — Calendar month, 1-12 (for example, 5 for May). Defaults to the current month.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — App context id. For a token with cross-context reach, this only restricts the `contexts` breakdown to that single app context — your account-wide totals are unaffected. For a token confined to one app context, your totals are *already* narrowed to it (see the operation description) regardless of this parameter; supplying it must name your own context or the request is refused.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">get_issuer</a>(...) -> IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single registered issuer by issuerId. Requires a root API key or the bootstrap's provisioning capability. A credential confined to one app context sees only an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId. A root API key sees every context. An ordinary bootstrap credential that didn't specify a context resolves to the `default` app context specifically, not every context — so this call returns 404 for an issuer registered under any other context unless you re-minted the bootstrap token pinned to that context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.get_issuer(
    issuer_id="auth0-prod",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**issuer_id:** `str` — The issuer's slug.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">update_issuer</a>(...) -> IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the mutable fields of a registered issuer: `subClaim`, `emailClaim`, `userinfoUri`, `emailVerifiedCheck`, `capturedClaims`, `acceptedIdTokenClientIds`, `authorizedParties`, `restrictedToDomain` (a new non-blank value must already be a VERIFIED domain for your account; an empty string clears it where permitted; see `IssuerUpdateRequest.restrictedToDomain` for the full semantics), `status` (`active`/`suspended` — a registration awaiting verification (`pending_verification`) accepts no status change until it is verified; a suspended registration is not used at token exchange, see `IssuerUpdateRequest.status`), and `selfSignupPolicies`. Fields omitted from the body are left unchanged (partial update). `issuer`, `jwksUri`, `audience`, and `contextId` are trust-anchor / routing-pin fields and are immutable via this route — supplying a value that differs from the current registration is rejected with 400; supplying the current value back is a no-op. Rotating a trust anchor requires deleting and re-registering the issuer, which is itself refused while any user is bound through it. **`subClaim` is identity-determining, not merely cosmetic**: it names which verified JWT claim is read as the federated user's identifier, so changing it on an issuer that already has bound users would silently re-identify (or, under self-signup, orphan) every one of them — changing it is therefore refused once any user has bound through this issuer, the same guard `DELETE` already applies, and is only free before the first real login. Requires a root API key or the bootstrap's provisioning capability, gated identically to every other operation on this surface. A credential confined to one app context may only update an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId. A root API key may update any issuer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.update_issuer(
    issuer_id="auth0-prod",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**issuer_id:** `str` — The issuer's slug.
    
</dd>
</dl>

<dl>
<dd>

**issuer:** `typing.Optional[str]` — Trust-anchor field — immutable. Present only so the current value may be echoed back without error; a differing value is rejected.
    
</dd>
</dl>

<dl>
<dd>

**jwks_uri:** `typing.Optional[str]` — Trust-anchor field — immutable. Present only so the current value may be echoed back without error; a differing value is rejected.
    
</dd>
</dl>

<dl>
<dd>

**audience:** `typing.Optional[str]` — Trust-anchor field — immutable. Present only so the current value may be echoed back without error; a differing value is rejected.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Routing-pin field — immutable. Present only so the current value may be echoed back without error; a differing value is rejected.
    
</dd>
</dl>

<dl>
<dd>

**sub_claim:** `typing.Optional[str]` — Updatable, but NOT a "safe" field in the sense the others on this object are: it names which verified JWT claim becomes a federated user's internal identity key, so changing it re-identifies (or, under self-signup, orphans) every user already bound through this issuer. Refused with 400 once the issuer has ever bound a user; freely updatable before that, and supplying the current value back is always a no-op. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**email_claim:** `typing.Optional[str]` — Updatable. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**userinfo_uri:** `typing.Optional[str]` — Updatable. The IdP's OIDC userinfo endpoint, used as a fallback email-resolution source when `emailClaim` misses on the presented access token. Omit to leave unchanged. See `IssuerRequest.userinfoUri` for the full semantics.
    
</dd>
</dl>

<dl>
<dd>

**email_verified_check:** `typing.Optional[IssuerUpdateRequestEmailVerifiedCheck]` — Updatable. Omit to leave unchanged. See `IssuerRequest.emailVerifiedCheck` for the full semantics.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Updatable. `active` or `suspended`. A suspended registration is not used at token exchange. A token that matches no other registration is refused with `404`, like one from an unregistered issuer. While a live registration is suspended, a token that also matches a test registration of your account is refused with `403`; a sign-in through a hosted MCP connector of the test environment is not affected. Existing bound users are unaffected until they next need a fresh exchange. A registration in `pending_verification` accepts no status change at all (only its own current status echoed back is tolerated) — prove control of the issuer with `POST /v1/auth/issuers/{issuerId}/verify` first — and `pending_verification` itself can never be set. Setting status to active on a domain-restricted registration is refused with 400 in the same cases as `restrictedToDomain`, and when its domain is not VERIFIED for your account. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**self_signup_policies:** `typing.Optional[typing.List[SelfSignupPolicy]]` — Updatable. Omit to leave unchanged; pass an empty list to disable self-signup entirely. See `IssuerRequest.selfSignupPolicies` for the full semantics — the same elevated-role restriction applies here. The list replaces the stored one as a whole: send every field of each entry you keep, including additional_role_ids.
    
</dd>
</dl>

<dl>
<dd>

**captured_claims:** `typing.Optional[typing.List[str]]` — Updatable. Omit to leave unchanged; pass an empty list to stop capturing any claim beyond email. See `IssuerRequest.capturedClaims` for the full semantics.
    
</dd>
</dl>

<dl>
<dd>

**accepted_id_token_client_ids:** `typing.Optional[typing.List[str]]` — Updatable. Omit to leave unchanged; pass an empty list to accept only the registration's `audience`. See `IssuerRequest.acceptedIdTokenClientIds` for the full semantics.
    
</dd>
</dl>

<dl>
<dd>

**authorized_parties:** `typing.Optional[typing.List[str]]` — Updatable. Omit to leave unchanged; pass an empty list to accept any client. See `IssuerRequest.authorizedParties` for the full semantics.
    
</dd>
</dl>

<dl>
<dd>

**restricted_to_domain:** `typing.Optional[str]` — Updatable. A NEW non-blank value must already be a VERIFIED domain for your account (same requirement as at registration), and is refused with 400 while another account's active registration of the same (issuer, audience) without `restrictedToDomain` was approved, or verified on 0.53.0 or later; an empty string clears this issuer to domain-less (unrestricted), and is refused with 400 unless this registration holds the unrestricted (issuer, audience) pair. A registration holds it if it was registered without a domain and then verified (it keeps it if later scoped to a domain); a registration created scoped to a domain never holds it, and neither does a registration made before Vectros recorded which one holds a pair. To get an unrestricted issuer in that case, delete the scoped registration, register a new issuer without `restrictedToDomain`, and verify it. An app context holds one issuer registration at a time, of any status, so a replacement in the same context is possible only after the delete succeeds. A registration that any user was created or matched through cannot be deleted (409): register the replacement under a different app context, which does not carry over the old context's users, roles or access profiles. A registration awaiting verification cannot be re-scoped. Omit to leave unchanged. See `IssuerRequest.restrictedToDomain` for the full semantics, including why this field is updatable while issuer/jwksUri/audience/contextId are not.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">delete_issuer</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deregisters a trusted third-party IdP issuer. Requires a root API key or the bootstrap's provisioning capability. A credential confined to one app context may only deregister an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId. A root API key may deregister any issuer. Refused if any user account was ever created or matched via this issuer (by a prior self-signup or accepted invite, through `POST /v1/auth/token/exchange`) — that access cannot be silently orphaned. This is unconditional on the affected users' `status`: suspending them first does not lift the refusal. **A bound registration cannot be replaced, self-service, within its own app context**: registering a replacement issuer under a different issuerId in the SAME context also fails, because the context's one-active-issuer claim is released only when THIS registration is deleted. Two real options: suspend this issuer (stops new exchanges immediately) and register a replacement under a DIFFERENT app context — note that targets a different context, so this context's existing users/roles/access profiles are not carried over; or contact support, who can force-release this registration so a replacement may be registered in the SAME context under a new issuerId. **The support path is not a lighter-weight alternative to the first — it PERMANENTLY RETIRES this issuerId and leaves every bound user unable to ever exchange through it again; it does not preserve continuity for them any better than registering under a different context does.** An issuer that has never been used for an exchange (no bound users yet) can always be deregistered.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.delete_issuer(
    issuer_id="auth0-prod",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**issuer_id:** `str` — The issuer's slug.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">list_issuers</a>(...) -> IssuerPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the issuers registered in your tenant. Requires a root API key or the bootstrap's provisioning capability. A credential confined to one app context sees only the issuers registered in that context; a root API key sees every context. An ordinary bootstrap credential that didn't specify a context resolves to the `default` app context specifically, not every context — so this call returns an empty page for a tenant whose issuers are all registered under a different context unless you re-minted the bootstrap token pinned to that context. Returns a `{data, nextCursor}` envelope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.list_issuers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor from a previous page's `nextCursor`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum registrations per page (1-100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">register_issuer</a>(...) -> IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Registers a trusted third-party IdP issuer that BYO-IdP token exchange (`POST /v1/auth/token/exchange`) may accept a `subject_token` from. Requires a root API key or the CLI bootstrap's provisioning capability — never an ordinary grantable scope. A credential authorized only via the provisioning capability may register only against the app context it is bound to; naming a different one returns 403. A root API key is unaffected and may register against any of its contexts. A registration without `restrictedToDomain` is created `pending_verification` with a one-time challenge (`verificationClaim`, `verificationNonce`, `verificationExpiresAt`) and accepts no token until you prove you control the issuer with `POST /v1/auth/issuers/{issuerId}/verify` or, when it cannot be verified with a claim challenge, until Vectros approves it (`POST /v1/auth/issuers/{issuerId}/request-approval`); it claims no `(issuer, audience)` pair until then, so registering never reveals whether another tenant holds one. A registration scoped to an already-verified domain with `restrictedToDomain` is `active` at once. Idempotent by `issuerId` within your tenant. If `issuerId` collides with a registration owned by a different app context than the one you're confined to, the request fails with 400 rather than returning that context's configuration. An app context may have one issuer registration at a time, including one still awaiting verification — delete the existing one first if you need to replace it. One issuer MAY serve several contexts, each via its own registration row with a distinct `audience`. Optionally name `restrictedToDomain` to scope this registration's (issuer, audience) uniqueness to a specific VERIFIED domain rather than the bare pair — see that field's own description. A domain-scoped registration proves control of the DOMAIN, not of the issuer itself: it routes only tokens carrying that domain's `hd` claim.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.register_issuer(
    issuer_id="auth0-prod",
    issuer="https://your-tenant.us.auth0.com/",
    jwks_uri="https://your-tenant.us.auth0.com/.well-known/jwks.json",
    audience="https://api.your-app.example.com",
    context_id="casework",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**issuer_id:** `str` — Short slug identifying this issuer within your tenant: 3-31 characters, a lowercase letter first, then lowercase letters, digits, or hyphens. Immutable once registered.
    
</dd>
</dl>

<dl>
<dd>

**issuer:** `str` — The IdP's `iss` claim value, exactly as it appears in tokens it issues.
    
</dd>
</dl>

<dl>
<dd>

**jwks_uri:** `str` — The IdP's remote JWKS endpoint, used to verify presented tokens' signatures. Must use the https:// scheme — an http:// endpoint is refused, since a plaintext fetch lets an on-path attacker substitute the signing keys this platform trusts for the issuer.
    
</dd>
</dl>

<dl>
<dd>

**audience:** `str` — The `aud` claim value a presented `subject_token` must carry. Must be globally unique in combination with `issuer` — use a distinct audience per environment/context sharing one IdP account (most OIDC providers support this as an ordinary per-API/application default).
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `str` — Which of your app contexts an exchanged token targets. Must be an existing app context (create it first via `POST /v1/app-contexts`). A credential authorized via the CLI bootstrap's provisioning capability may only name the app context it is itself bound to; naming another one is refused. A root API key may name any of its contexts.
    
</dd>
</dl>

<dl>
<dd>

**sub_claim:** `typing.Optional[str]` — The claim in the IdP's token that carries the subject identifier. Defaults to `sub` if omitted.
    
</dd>
</dl>

<dl>
<dd>

**email_claim:** `typing.Optional[str]` — The claim in the IdP's token that carries the subject's email, used for first-login invite matching. Defaults to `email` if omitted.
    
</dd>
</dl>

<dl>
<dd>

**userinfo_uri:** `typing.Optional[str]` — The IdP's OIDC userinfo endpoint. Optional. Presented tokens are access tokens, which under OIDC don't carry `email` unless the IdP was specifically configured to add it — if `emailClaim` misses on the presented token, and `userinfoUri` is configured, Vectros falls back to calling this endpoint (with the presented token as the bearer credential) and reads `emailClaim` from its JSON response instead. Omit to leave the fallback disabled — a token that doesn't carry the configured email claim then fails first login (no fallback is attempted). Must use the https:// scheme — an http:// endpoint is refused, since the request carries your presented token as a bearer credential and a plaintext fetch lets an on-path attacker both harvest it and control the response this platform trusts back.
    
</dd>
</dl>

<dl>
<dd>

**email_verified_check:** `typing.Optional[IssuerRequestEmailVerifiedCheck]` — How the token exchange treats the IdP's `email_verified` claim where it relies on the email: matching a first sign-in to a pending invitation, and the email stored on a self-signup. `refuse_explicit_false` (the default) refuses an email the IdP marks `email_verified: false` and accepts one with no flag; `require_true` accepts an email only when the IdP marks it `email_verified: true`; `off` does not read the claim. The flag is read from the same place as the email: the presented token, or the userinfo response when the email came from there. It is read only when `emailClaim` is `email`, the claim `email_verified` describes: with any other `emailClaim` there is no flag, so `require_true` refuses every email. Use `require_true` when your IdP lets an account set an email it has not verified.
    
</dd>
</dl>

<dl>
<dd>

**self_signup_policies:** `typing.Optional[typing.List[SelfSignupPolicy]]` — Opt-in self-service signup: a list of entries, each a signup_type and a role_id, optionally with additional_role_ids. When a first-time exchange caller presents no invite token but names a signup_type matching one of these (or omits signup_type and exactly one entry exists), a brand-new user is created and bound to that entry's role, with any additional roles composed after it — no invite required. Every entry must, by construction, be something you're willing to grant to ANY caller who can present a token from this issuer: no entry may target a role, or a combination of roles, carrying elevated (provisioning or wildcard) scope — rejected. Omit entirely to leave self-signup disabled (the default).
    
</dd>
</dl>

<dl>
<dd>

**captured_claims:** `typing.Optional[typing.List[str]]` — Opt-in additional identity-claim capture. A list of OIDC claim names — beyond `emailClaim`, which keeps its own dedicated field — to capture from this issuer's tokens on every successful token exchange and store as your tenant's copy of what the identity provider asserts. Not a fixed set: name whatever claims this IdP actually asserts (standard, e.g. `name`/`phone_number`/`address`, or your IdP's own custom claims). Each claim is read from the verified token first, falling back to `userinfoUri` (if configured) only for names still missing after that. Omit entirely to capture nothing beyond email (the default).
    
</dd>
</dl>

<dl>
<dd>

**accepted_id_token_client_ids:** `typing.Optional[typing.List[str]]` — Optional extra `aud` values an ID token from this issuer may carry when an end user presents it to confirm a recent sign-in before deleting their own account (`/v1/me/erasure`). The registration's `audience` is always accepted. List your app's client ids here when your registered `audience` is an API rather than the app (as with Auth0, whose ID tokens carry the application's client id); Amazon Cognito and Firebase need nothing here. Used only for that check, never for the token exchange, so it cannot change who can sign in. List only clients you control: an ID token issued to any listed client counts as the user's sign-in. At most 10 entries.
    
</dd>
</dl>

<dl>
<dd>

**authorized_parties:** `typing.Optional[typing.List[str]]` — Optional. The client ids allowed to request tokens for this registration. When set, a token's `azp` claim must be one of them, or the exchange answers 401. A token without `azp` counts as requested by the registration's own audience, which must then be in the list. If your provider sends no `azp`, this setting cannot tell your apps apart: register a separate audience for each app. List every app that signs users in, including mobile apps and the OAuth client of a hosted connector. Leave empty to accept any. Self-signup with Google needs `restrictedToDomain` or `authorizedParties`. With personal Microsoft accounts it needs `authorizedParties`. GitHub Actions and gitlab.com cannot have self-signup. At most 10 entries.
    
</dd>
</dl>

<dl>
<dd>

**restricted_to_domain:** `typing.Optional[str]` — Opt-in domain-capture proof of issuer control. When set, this registration's (issuer, audience) uniqueness is scoped to this specific domain rather than the bare pair. It yields to another account's active registration of the same (issuer, audience) that has no `restrictedToDomain` and was approved, or verified on 0.53.0 or later: registering it is refused with 400 while one exists, and it receives sign-ins only while its domain is VERIFIED for your account. REQUIRES a VERIFIED domain for your account, proven in the developer portal by your account owner (POST /developer/domains, then /verify — not reachable with an API key; the owner verifies the domain once, then this field references it by name) — registration is refused with 400 if the domain isn't already verified. At token-exchange time, this issuer's tokens are matched only when they carry an `hd` claim equal to this domain (the OIDC hosted-domain convention — Google emits this natively for Workspace/Cloud-org accounts; other IdPs need a claims-mapping rule configured to emit a claim literally named `hd`). Updatable later via PUT (unlike issuer/jwksUri/audience/contextId) — changing it never re-points an already-bound user's trust anchor or identity, only future routing eligibility; see `IssuerUpdateRequest.restrictedToDomain`. Omit for a domain-less registration: it is created `pending_verification` and accepts no token until you prove you control the issuer with `POST /v1/auth/issuers/{issuerId}/verify`. A token with no `hd` claim can only ever match a domain-less registration.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">request_issuer_approval</a>(...) -> IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Asks Vectros to approve a `pending_verification` registration that cannot be verified with a claim challenge: you cannot add a claim at the identity provider, or the issuer publishes no OpenID Connect discovery document. An operator can approve an issuer that many organizations share, for example that of Google (`https://accounts.google.com`). Self-signup with Google needs `restrictedToDomain` or `authorizedParties`. With personal Microsoft accounts it needs `authorizedParties`. GitHub Actions and gitlab.com cannot have self-signup. Until Vectros approves it, the registration accepts no tokens. The first request extends the challenge to 30 days from the request; repeating it updates the note. After a denial you may request once more. Requires a root API key or the provisioning capability. A credential confined to one app context can only request approval for an issuer registered in that context; any other issuerId returns 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.request_issuer_approval(
    issuer_id="auth0-prod",
    note="note",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**issuer_id:** `str` — The issuer's slug.
    
</dd>
</dl>

<dl>
<dd>

**note:** `str` — Who you are, why this issuer cannot be verified with a claim challenge, and how we can confirm you control it. Up to 2,000 characters.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">verify_issuer</a>(...) -> IssuerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Proves you administer the IdP application a `pending_verification` registration names, activating it. A registration created without `restrictedToDomain` accepts no tokens until this succeeds. Configure your IdP, with an admin-controlled rule (an Auth0 Action, an Okta inline hook, an Entra claims-mapping policy, a Keycloak protocol mapper), to add the registration's `verificationClaim` to the tokens it issues, set to its `verificationNonce`; sign in once; and send that token here. The `jwksUri` you registered must be exactly the `jwks_uri` your issuer's OpenID Connect discovery document (`<issuer>/.well-known/openid-configuration`) publishes, and the token must verify against that key set — an issuer that publishes no discovery document cannot be verified this way; ask Vectros to approve it instead with `POST /v1/auth/issuers/{issuerId}/request-approval`. The token is checked and discarded; it is never stored. The `(issuer, audience)` pair is claimed at this moment, so a pair another registration already holds is refused with 400. A challenge expires 7 days after registration, or 30 days after a request for approval; an expired registration cannot be verified — delete it and register again. Requires a root API key or the bootstrap's provisioning capability, gated identically to every other operation on this surface. A credential confined to one app context may only verify an issuer registered in that context; naming one registered in another context returns 404, identically to a nonexistent issuerId.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.verify_issuer(
    issuer_id="auth0-prod",
    token="token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**issuer_id:** `str` — The issuer's slug.
    
</dd>
</dl>

<dl>
<dd>

**token:** `str` — A JWT your IdP issued for a real login, carrying the issuer's `verificationClaim` with the registration's `verificationNonce`. It is checked against the issuer's own published key set, then discarded — it is never stored or used to sign anyone in.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">ping</a>() -> PingResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the identity bound to your credential — your account, principal type, key id, and scope details — so you can confirm who you are authenticated as and that the credential is valid. MCP clients use this to render "signed in as ..." in a chat UI without a separate identity endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.ping()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">list_profiles_for_principal</a>(...) -> AccessProfilePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the access profiles for the given principal. Looking up your OWN principal — or holding the `context-directory-read` capability — returns the profiles across ALL of your contexts, letting you answer questions like "which apps does this user have access to?". A context-bound credential looking up a DIFFERENT principal instead sees only that principal's profile in your credential's own context (at most one result), never across contexts it has no authority over. Results are always confined to your account. Requires the `profiles:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.list_profiles_for_principal(
    principal_id="usr_6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**principal_id:** `str` — Identifier of the principal to look up — a user (`usr_<userId>`) or an API key (`key_<keyId>`).
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` from the previous page to fetch the next page; omit it for the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of access profiles to return per page (1–100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">list_public_app_keys</a>(...) -> PublicAppKeyPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the publishable app keys of your credential's environment, active and revoked, a page at a time. A credential confined to one app context lists only that context's keys, so its page can be shorter than `limit` while `nextCursor` is not null: keep paging, passing `nextCursor` as `startFrom`, until it is null. Server secrets and token secrets are never listed. Requires the `public-keys:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.list_public_app_keys()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The page size, 1 to 100 (default 50).
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — The `nextCursor` of the previous page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">create_public_app_key</a>(...) -> PublicAppKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Issues a publishable app key for one app context. Anonymous visitors send it as the `k` query parameter to read that context's public views; it grants nothing else. A browser key (`pub`) is meant to ship in web pages. A server key (`pubs`) also gets a server secret, returned in this response, which your server sends in the `X-Vectros-Public-Server-Secret` header. Requests that carry it get a higher limit on uncached reads and searches, 10 times a browser key's. One address is still limited to 9,000 public requests per 5 minutes across all keys. A browser key issued with `tokenMode` `required` also gets a token secret, returned in this response: your server uses it to sign a short-lived token for each visitor, and every request with the key must carry one in the `X-Vectros-Public-Token` header. An app context holds at most two active keys, browser and server keys counted together. To replace a key without a gap, the context must hold only one active key: issue the new key, move your pages to it, then revoke the old one. If it already holds two, revoke the older key first: revoking a key also revokes every older key of the app context, so revoking the newer one revokes both. Pages using a revoked key stop working until you issue its replacement. Send an `Idempotency-Key` header to retry safely: a retry returns the key the first request issued, with the same server secret for a server key and the same token secret for a key that requires tokens. Requires the `public-keys:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.create_public_app_key()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — A value you generate per issue: 1 to 128 of `A-Za-z0-9._:-`. For at least 30 days, a retry with it returns the original key, with the same server secret for a server key and the same token secret for a key that requires tokens.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context the key serves. Defaults to your credential's own context. A credential confined to one context can issue keys only for that context.
    
</dd>
</dl>

<dl>
<dd>

**key_class:** `typing.Optional[CreatePublicAppKeyRequestKeyClass]` — `pub` (the default) for a browser key that ships in web pages, or `pubs` for a server key whose server secret is returned in the create response.
    
</dd>
</dl>

<dl>
<dd>

**token_mode:** `typing.Optional[CreatePublicAppKeyRequestTokenMode]` — `off` (the default) or `required`. With `required`, every request with the key must carry a token in the `X-Vectros-Public-Token` header: a JWT that your server signs with the key's token secret and that expires at most 15 minutes ahead. `tokenSecret` in the response describes the format. Browser keys only. It applies to this key alone: any other active key of the app context that does not require tokens still reads the public views without one.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">revoke_public_app_key</a>(...) -> RevokedPublicAppKeys</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revokes a publishable app key. Revoking a key also revokes every older key of the same app context, because a revocation applies to every key version below a minimum: the response lists every key it covers. Revoked keys stop being accepted shortly after the revocation. Revocation is permanent; issue a new key to replace it. Revoking an already revoked key repeats the revocation and returns the same list. Requires the `public-keys:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.revoke_public_app_key(
    key_id="keyId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**key_id:** `str` — The key's `keyId`, as returned when it was issued.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">mint_token</a>(...) -> MintTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a short-lived JWT bearer token restricted to specific actions and, optionally, to a particular user or identity entity (in any namespace). Use this to hand a narrowly-scoped credential to a browser or downstream service so it never sees your root API key. Only callable with a root API key (`sk_*`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, ScopeRequest

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.mint_token(
    user_id="550e8400-e29b-41d4-a716-446655440000",
    scope=ScopeRequest(
        allowed_actions=[
            "records:crud",
            "schemas:r"
        ],
        identity={
            "userId": "550e8400-e29b-41d4-a716-446655440000"
        },
        data_scope={
            "scope:org": [
                "6ba7b810-9dad-11d1-80b4-00c04fd430c8"
            ]
        },
    ),
    expires_in_seconds=3600,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scope:** `ScopeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — The Vectros user ID of the end user this token is minted for. This is the UUID returned when you created the user via `POST /v1/users`. Optional — omit it for service-to-service tokens that have no specific user context. If provided, it must reference a real user in your account. Use `GET /v1/users?externalId={yourId}` to resolve your own system's user ID to the Vectros user ID. Where your account has the per-user controls enabled and the token's app context meters by user, the token's writes, searches and runs (not inference) count toward this user's per-user burst limit, and its writes count toward this user's monthly usage cap. On its own, `userId` does NOT make the token act as this user: records the token creates are not owned by the user, and `${{ self.userId }}` does not resolve, unless you also set `scope.identity.userId`. When both are set and differ, the per-user limits count the `scope.identity.userId` user.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to mint the token into. Optional — omit it to inherit your own credential's context (a root API key defaults to `default`). Must reference an app context that already exists in your tenant (create one via `POST /v1/app-contexts`); an unrecognized value returns a uniform `404 not found`. Only meaningful for root API key callers — this endpoint is root-key-only, so there is no confined credential this could let reach a context it doesn't hold.
    
</dd>
</dl>

<dl>
<dd>

**expires_in_seconds:** `typing.Optional[int]` — How long the token remains valid, in seconds. From 1 to 3600 (1 hour), which is also the default. A value outside that range is refused with 400.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">create_invite</a>(...) -> CreateInviteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Invite a new member to one of your app contexts by email, OR grant an existing member access to an additional app context by inviting their same email again. Idempotent on the combination of context and email: re-inviting the same email into the SAME context rotates the token and resends the invitation rather than creating a duplicate — this requires the `users:r` and `users:u` scopes in addition to `users:c`, because resending rotates a credential on an existing invitation and invalidates any link already sent. Without them the collision returns 409 instead, with no invitation details and no change to the outstanding invitation. Inviting the SAME email into a DIFFERENT app context in this tenant, where that email already resolves to an existing member: if that member is active AND already has (or, once accepted, will have) a credential that works for the new context's own identity provider, this immediately grants them access to the new context (no email is sent — there is nothing to accept, `emailSent` is false) — this additionally requires the `users:r` scope (no `users:u`, since nothing is mutated), because the response names the existing member's userId, a fact about them your credential could not otherwise learn through this endpoint. If that active member's ONLY existing credential is for a DIFFERENT identity provider than the one the new context uses, a normal, independent invitation is created instead (its own new member id, a real token/accept link) — attaching them silently would leave no way for them to ever actually sign in to that context. If the existing member's original invitation is still pending, this attaches the new context's access to that same outstanding invitation and rotates its token (`users:r`+`users:u`, same as an ordinary resend — both the disclosure and the credential rotation apply here). A SUSPENDED member's email does not get new-context access this way — reactivate them explicitly first. Returns HTTP 201 in every one of those cases. Returns 409 if that email already belongs to an active or suspended member of THIS specific app context, already has a PENDING invitation for THIS specific app context, or resolves to an existing member elsewhere in the tenant and your token lacks the additional scope the grant/attach requires (`users:r`, or `users:r`+`users:u` for the still-pending case). An email that already has an identity in your OTHER tenant (test vs. live) is not a collision either — it creates an additional, independent membership in this tenant for that same identity. When `sendEmail` is false, the response includes the raw token and a ready-to-use accept link so you can deliver the invitation through your own email provider. Requires the `users:c` scope — or, for a credential scoped to a single app context, the `member-lifecycle` capability plus the matching `profiles:c`/`profiles:r`/`profiles:u` grant(s) in that context, as an equally sufficient alternative to every `users:c`/`users:r`/`users:u` requirement in this description. Invitation emails are limited per environment and UTC day on the Free, Starter and Pro plans. Past that number, a request that would send an email is refused with 429 (`INVITE_EMAIL_DAILY_LIMIT`) and nothing is created or changed. Requests with `sendEmail` false are not limited.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, AccessProfileSpec

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.create_invite(
    email="bob@example.com",
    context_id="myapp",
    access_profile=AccessProfileSpec(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateInviteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">resend_invite</a>(...) -> CreateInviteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resend an outstanding invitation, identified by its email and app context. Rotates the invitation token and extends its expiry, then (when `sendEmail` is true) re-delivers the email. Rotating the token invalidates any previously issued link for this invitation, so only the newest link works. The invitee's pending permissions are left unchanged: the request body requires `accessProfile`, but its value is ignored here. Because this rotates a credential on an existing invitation, it requires the `users:c`, `users:r` and `users:u` scopes — or, for a credential scoped to a single app context, the `member-lifecycle` capability plus the matching `profiles:c`/`profiles:r`/`profiles:u` grant(s) in that context. Invitation emails are limited per environment and UTC day on the Free, Starter and Pro plans. Past that number, a request that would send an email is refused with 429 (`INVITE_EMAIL_DAILY_LIMIT`) and nothing is created or changed. Requests with `sendEmail` false are not limited.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, AccessProfileSpec

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.resend_invite(
    email="bob@example.com",
    context_id="myapp",
    access_profile=AccessProfileSpec(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateInviteRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">assume_token</a>(...) -> TokenAssumeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Re-mints the presented `st_*` scoped token with one or more `identity.<namespace>` values changed — for a caller whose role or access profile explicitly grants assuming those values (an invited hr-admin, a multi-org case-handler) and needs to change which value new writes place records under. The request body names one or more namespaces in canonical `scope:<namespace>` form, e.g. `{"scope:org": "orgB"}` — each value must be a plain literal, never a `${{ ... }}` placeholder. When you name MORE THAN ONE namespace, a single one of your roles must grant all of them together: the combination is never assembled from two different roles. An access profile with inline `scopes` counts here as one role, with its own `assumable`. `st_*`-only — a root API key or `ssk_*` scoped API key gets 403. 

**Only an original token may assume.** A token produced BY this endpoint cannot assume again (403) — every assume starts from the token you exchanged for, so the identity you end up with is always one a single role explicitly granted rather than a combination reached by chaining calls. Keep your original token if you need to switch more than once, or exchange for a new one. 

**Entitlement is checked LIVE, against your roles as they are right now** — not against a copy frozen into your token when it was minted. The requested value must be explicitly granted by a role's `assumable` field for that namespace: a POINT check against the one value requested, and a deliberately separate, explicitly-authored question from what the role's `data_scope` permits reading or writing. Holding broad `data_scope` reach in a namespace does NOT by itself grant assuming any value in it. 

**What is preserved, and what is not.** Every clause of your token that does not reference a requested namespace is preserved verbatim, as are all other claims (`partner_user_id`, `context_id`, mint attribution). Clauses that DO reference a requested namespace are kept only if they come from a role that authorized the new value. A role that does not authorize it loses all of its clauses touching that namespace — including any scoped to the value you already held. Assume into a value one role grants and you keep that role's reach, not the reach of roles that do not grant it. 

The re-minted token's `exp` is IDENTICAL to the presented token's — this call can never extend a session's life. An `st_*` token cannot be revoked: it ends at its expiry, and one that names a user is refused with 403 within about two minutes of that user being deleted or suspended. Errors use the ordinary Vectros `{"message":...}` shape, not the OAuth envelope `POST /v1/auth/token/exchange` uses.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.assume_token(
    request={
        "scope:org": "orgB"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.Dict[str, typing.Any]` — One or more `scope:<namespace>` keys, each mapped to the plain literal value to assume. Every named namespace must be granted by ONE single composing role.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.auth.<a href="src/vectros/auth/client.py">exchange_token</a>(...) -> TokenExchangeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

OAuth 2.0 token exchange, modelled on RFC 8693, with differences: the request body is JSON (an OAuth library that sends a form body does not work with this endpoint and is answered `400`), a `subject_token` that fails verification is answered `401`, and an unknown issuer `404`. Trades a JWT issued by a third-party identity provider you've registered (`POST /v1/auth/issuers`) for a Vectros `st_*` scoped bearer token — no Vectros credential required to call this endpoint. The exchanged token's scope is resolved entirely server-side from the matched user's access profile; this endpoint accepts no caller-supplied scope, resource, or audience parameter (RFC 8693 §2.1's `resource`/`audience`/`scope` are not used: the registered `(issuer, audience)` pair alone pins the target tenant and app context). On a first-time login (no existing Vectros identity for this subject), two opt-in binding paths exist: `invite_token` (a `PENDING` sub-user invitation), and — if the registration declares one or more self-signup policies — `signup_type` (a brand-new user is created and bound to the policy's configured role). If `invite_token` is present at all, it is the ONLY path tried — a failed invite never falls through to self-signup. A first sign-in whose verified email has a pending invitation to this app context is not signed up either: it is refused with 403 until the user signs in with the `invite_token`. Neither field is required for a subject with an existing identity. If your issuer is registered against more than one app context (each via its own audience), `context_id` selects which one to target; omit it when your token's `aud` claim matches only one registered context — the common case. Uses the OAuth-standard error envelope (`{"error":..., "error_description":...}`, RFC 6749 §5.2), NOT this API's usual `{"message":...}` shape. The one exception is the per-IP `429`, which the edge returns before the request reaches this endpoint, in this API's rate-limit shape (`{"errorCode":"RATE_LIMITED",...}`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.auth.exchange_token(
    grant_type="urn:ietf:params:oauth:grant-type:token-exchange",
    subject_token="subject_token",
    subject_token_type="urn:ietf:params:oauth:token-type:jwt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**grant_type:** `str` — Must be exactly `urn:ietf:params:oauth:grant-type:token-exchange`.
    
</dd>
</dl>

<dl>
<dd>

**subject_token:** `str` — The IdP-issued JWT to exchange for a Vectros-scoped token.
    
</dd>
</dl>

<dl>
<dd>

**subject_token_type:** `str` — The type of `subject_token`. Accepted: `urn:ietf:params:oauth:token-type:jwt` and `urn:ietf:params:oauth:token-type:id_token`.
    
</dd>
</dl>

<dl>
<dd>

**requested_token_type:** `typing.Optional[str]` — Accepted-and-ignored if present (this contract mints exactly one token shape). Optional.
    
</dd>
</dl>

<dl>
<dd>

**invite_token:** `typing.Optional[str]` — The `inv_*` invitation token from a sub-user invite email, when this exchange is a first-time login for a subject with no existing Vectros identity yet. Not part of RFC 8693 — a Vectros-specific extension field, additive to the standard grant. Omit for a subject that already has an active Vectros identity. Required for the first login of an invited user. Delivered to the end user out-of-band (the invite-email link flow), never generated by this endpoint.
    
</dd>
</dl>

<dl>
<dd>

**signup_type:** `typing.Optional[str]` 

Selects which self-service signup policy to apply for a first-time login with NO invite token, when the registered issuer declares one or more `selfSignupPolicies` (`POST /v1/auth/issuers`). A plain client-supplied selector, not a value your identity provider needs to assert. Omit when the issuer has exactly one policy entry (the unambiguous default); required to pick among multiple. Ignored entirely if the caller already has an existing Vectros identity, presented an `invite_token`, or the issuer offers no self-signup policies at all.

`signup_type` never selects a privilege level, only WHICH pre-authored, already-open policy entry to bind to. Every `selfSignupPolicies` entry is, by construction, something you already decided ANY caller who can present a token from this issuer may have — self-service, no invite, is exactly that decision, so there is no privilege differential between entries for a caller to escalate into by naming a different one than your frontend intended. The platform independently enforces that this is actually true (no entry may ever resolve to an elevated role) regardless of what this field's value is. Because "any caller who can present a token from this issuer" is the real trust boundary, decide who can obtain one before you turn self-signup on. For an issuer that many organizations share, see `authorizedParties` and `restrictedToDomain` of the registration.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Selects which app context to target, for an issuer registered against more than one (each via its own `POST /v1/auth/issuers` row and a distinct `audience`). Not part of RFC 8693 — a Vectros-specific extension field, additive to the standard grant. Omit when your `subject_token`'s `aud` claim matches only one registered context (the common case). When your token's `aud` claims could match MORE than one of your registered contexts, name the one you want; a mismatch (naming a context this issuer is not registered against) is refused identically to an unrecognized issuer — the response does not distinguish the two.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Migrations
<details><summary><code>client.migrations.<a href="src/vectros/migrations/client.py">list_migration_failures</a>(...) -> MigrationFailurePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The records a migration's script could not finish with, newest first, each with what went wrong. A failure is listed for 30 days. To try these records again, start a migration with `failuresOf`. Requires the `migrations:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.migrations.list_migration_failures(
    id="9f86d081884c7d659a2feaa0c55ad015",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The migration's id.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The page size, 1 to 100 (default 20).
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — The `nextCursor` of the previous page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="src/vectros/migrations/client.py">get_migration</a>(...) -> Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A migration, its status and its counts so far. Requires the `migrations:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.migrations.get_migration(
    id="9f86d081884c7d659a2feaa0c55ad015",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The migration's id.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="src/vectros/migrations/client.py">list_migrations</a>(...) -> MigrationPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The migrations of your app context, newest first, dry runs included. Requires the `migrations:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.migrations.list_migrations()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The page size, 1 to 100 (default 20).
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — The `nextCursor` of the previous page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="src/vectros/migrations/client.py">start_migration</a>(...) -> Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs one of your scripts over the records a type already has, in the background, a batch at a time. The script receives each batch as `input.records` and changes the records itself, so its writes are ordinary ones: they are versioned, charged, and fire webhooks and triggers. The writes of one batch are saved together or not at all. A record the script cannot finish with is listed as a failure and the migration goes on. Records created after the start are not walked. Use `dryRun` first to see what the script would do. One migration runs per type at a time, and two in each environment (live and test separately). If a migration started with the same request is still running, that one is returned when you hold `migrations:r`. Send an `Idempotency-Key` to make a retry safe after the first migration has ended too. Requires the `migrations:c` scope, and `scripts:x` on the script.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, ScriptRefRequest

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.migrations.start_migration(
    idempotency_key="backfill-region-2027-01",
    schema_id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    script_ref=ScriptRefRequest(
        name="notify-assignee",
        version="3",
    ),
    principal_id="usr_1a2b3c4d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**schema_id:** `str` — The id of the schema whose existing records the script runs over.
    
</dd>
</dl>

<dl>
<dd>

**script_ref:** `ScriptRefRequest` 
    
</dd>
</dl>

<dl>
<dd>

**principal_id:** `str` — The service user the script runs as: `usr_` followed by the user's id. It needs an active access profile in this app context. The changes the script makes are recorded as this user's.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A start repeated under the same key within 24 hours, by the same credential, receives the first attempt's response and starts nothing, when that attempt succeeded; a refused or failed attempt is not remembered, so a retry is decided again. The body is compared byte for byte; the same key with a different request is `422`.
    
</dd>
</dl>

<dl>
<dd>

**role_ids:** `typing.Optional[typing.List[str]]` — The roles whose clauses the script runs with. Provide exactly one of `roleIds` or `scopes`. A change to a role takes effect at the next batch: the migration uses only the clauses the role had at the start and still has unchanged, and stops with `GRANT_UNRESOLVED` when they no longer read and update every record of the type.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `typing.Optional[typing.List[ScopeClause]]` — The clauses the script runs with, in the shape a role's are. Provide exactly one of `scopes` or `roleIds`. The grant may name only `records`, `documents`, `folders`, `entities` and `search`, may not exceed your own, and must read and update every record of the type.
    
</dd>
</dl>

<dl>
<dd>

**params:** `typing.Optional[typing.Dict[str, typing.Any]]` — A JSON object the script receives as `input.params`. At most 4 KB. When the script version declares an `inputSchema`, this object is checked against it before the migration starts.
    
</dd>
</dl>

<dl>
<dd>

**dry_run:** `typing.Optional[bool]` — `true` to run the script over a sample of the records without saving anything it writes, and then count the rest. Running the script is still charged. The conditions of `records.setIf`, `records.deleteIf` and `records.check` and the limits of `records.increment` are not tested, so a real run can fail on them. Default `false`.
    
</dd>
</dl>

<dl>
<dd>

**dry_run_records:** `typing.Optional[int]` — With `dryRun`, how many records the script is run over. There is no maximum: to cover every record, give a number larger than the number of records.
    
</dd>
</dl>

<dl>
<dd>

**batch_size:** `typing.Optional[int]` — How many records the script receives at a time. All the writes of a batch are saved together, or none are.
    
</dd>
</dl>

<dl>
<dd>

**max_failures:** `typing.Optional[int]` — The migration ends as `FAILED` when this many records have failed since it started or was last resumed, if records are left to walk. You can resume it.
    
</dd>
</dl>

<dl>
<dd>

**failures_of:** `typing.Optional[str]` — The id of an earlier migration of the same schema. Only the records listed in its failures are walked. Failures are listed for 30 days.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="src/vectros/migrations/client.py">resume_migration</a>(...) -> Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Continues a migration that was stopped, failed or reached the credit limit, from where it was. Records already walked, the failed ones included, are not walked again; start a migration with `failuresOf` to try those. Whoever resumes needs everything starting it needs. Requires the `migrations:u` scope, and `scripts:x` on the script.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.migrations.resume_migration(
    id="9f86d081884c7d659a2feaa0c55ad015",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The migration's id.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.migrations.<a href="src/vectros/migrations/client.py">stop_migration</a>(...) -> Migration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops a migration or dry run. A batch being run when you stop it is not saved. Records already changed stay changed and stay charged. Resume the migration to go on from where it stopped. Stopping one that has already ended changes nothing, except that one waiting at the credit limit no longer continues by itself. Requires the `migrations:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.migrations.stop_migration(
    id="9f86d081884c7d659a2feaa0c55ad015",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The migration's id.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agents
<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">list_agents</a>(...) -> AgentPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of the agents in the app context, newest first, each at its latest version. A caller holding `runs:c` but not `agents:r` gets only each agent's `id`, `name`, `description`, `latestVersion` and `status`, and only for the agents its `runs:c` grant covers: a grant naming agents (`runs:c:<agent>`) lists those agents alone, in one page with no `nextCursor`. Retired and purged agents are left out unless `includeRetired=true`. Requires `agents:r` or `runs:c`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.list_agents()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to act in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**include_retired:** `typing.Optional[bool]` — When `true`, also return retired and purged agents.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor: pass the `nextCursor` of the previous page; omit it for the first page. Opaque — echo it back unchanged.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of agents per page, 1-100; defaults to 20. A page of full definitions holds at most 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">create_agent</a>(...) -> AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a new agent at version 1, or returns the existing agent of this name unchanged. With `?upsert=true` an existing agent whose definition differs gets a new version instead. Requires the `agents:c` scope; with `?upsert=true` and an existing agent of that name it also requires `agents:u`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.create_agent(
    model="claude-sonnet-5-5",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AgentDefinitionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true` and an agent of this name exists, write a new version if its definition differs (nothing is written if it is identical).
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to act in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">get_agent</a>(...) -> AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the agent at its latest version, or at `version`, with `periodUsage`: what its runs have spent and hold in the current instance of each period it counts. Requires the `agents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.get_agent(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to act in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[int]` — The version to return; defaults to the latest.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">update_agent</a>(...) -> AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores the body as the agent's next version. Earlier versions never change. Every optional field you leave out takes its default; `model` is required. With `?restore=true` a retired agent becomes active again with this version. Requires the `agents:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.update_agent(
    id="id",
    model="claude-sonnet-5-5",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `AgentDefinitionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**restore:** `typing.Optional[bool]` — When `true`, restore a retired agent with this version. A purged agent cannot be restored.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to act in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">delete_agent</a>(...) -> AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retires the agent: its versions stay readable, it leaves the default listing, and it can be restored. With `?purge=true` a retired agent's content (every version's prompt, description, tools, model, limits and budget) is erased, leaving its id, name, version numbers and timestamps; its change history keeps only a one-way hash of the prompt, description and tools. If the agent is restored while a purge is running, the purge stops (409) and versions it already erased stay erased; purge it again after retiring it. With `?purge=true&version=N` one version that is not the latest is erased. The name of a purged agent stays reserved. Requires the `agents:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.delete_agent(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**purge:** `typing.Optional[bool]` — When `true`, erase content instead of retiring.
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[int]` — With `purge=true`: erase only this version, which must not be the latest.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to act in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">list_agent_versions</a>(...) -> AgentPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of the agent's versions, newest first: who wrote each and when, and whether it was purged. With `includeContent=true` each entry carries its full definition. Requires the `agents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.list_agent_versions(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to act in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**include_content:** `typing.Optional[bool]` — When `true`, each entry carries its full definition.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor: pass the `nextCursor` of the previous page; omit it for the first page. Opaque — echo it back unchanged.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of versions per page, 1-100; defaults to 20. With `includeContent=true` a page holds at most 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">cancel_run</a>(...) -> Run</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops a run. The answer is `202` with the run still `RUNNING`: read it with `GET /v1/runs/{id}` to see it end. A model call in progress is cut within a few seconds; a tool call in progress is first allowed to finish, for up to about 45 seconds, so its change is recorded and billed, and the run stops as soon as it has. The run then ends `CANCELLED` with `errorCode` `CANCELLED_BY_CALLER`, unless it had already completed, in which case it stays `COMPLETED`. Its reservation is settled once, like any run's: a model call in progress when it stopped is charged up to its maximum. A run that has ended (or that had not started, which this cancel ends) answers `200` with its final state, so a cancel can always be retried. A run can be cancelled by the credential that started it (for a token bound to a user, by that user) and by your root key. Requires the `runs:c` scope; with `runs:r` as well the answer is the whole run, otherwise only its `id`, `status`, `terminal`, `reason` and `errorCode`. A grant naming an agent (`runs:c:<agent>`, `runs:r:<agent>`) reaches only runs of that agent: any other run answers `404` to the cancel, and the whole run is returned only when `runs:r` names its agent too. Takes no body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.cancel_run(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context the run is in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">get_run</a>(...) -> Run</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the status and metadata of one run: the agent version that ran, how it ended, its tool calls (never their arguments or results) and what it was charged. It never returns text: the answer is delivered only in the run's stream. A run is visible to the credential that started it (for a token bound to a user, to that user) and to your root key, and is kept for at least 30 days after it ends. Requires the `runs:r` scope. A grant naming an agent (`runs:r:<agent>`) reads only runs of that agent; any other run answers `404`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.get_run(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context the run is in. Only a credential that is not confined to one app context (a root key) may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context (`default` for a root key).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">list_runs</a>(...) -> RunPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of runs, newest first. Each run is what `GET /v1/runs/{id}` returns without `usage` (read a run by its id for its charge). A credential lists the runs it started (for a token bound to a user, that user's runs) in its app context. Your root key lists every run, so it must name `contextId` (that context's runs), `userId` (the runs started by tokens bound to that user; across your app contexts, grouped by context and newest first within each, unless `contextId` is named too), or both. Requires the `runs:r` scope. A grant naming agents (`runs:r:<agent>`) lists only runs of those agents. Runs are kept for at least 30 days after they end. A page may hold fewer runs than `limit`, or none, while `nextCursor` is present: a request reads a bounded part of the runs it could list, so a filter that matches few of them returns a short page to go on from. Keep reading until `nextCursor` is absent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.list_runs()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to list. Only a credential that is not confined to one app context may name another context; a confined credential naming a context other than its own gets `403`. Omit it to use your credential's context; your root key must name it or `userId`.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Root key: list the runs started by tokens bound to this user (not runs started by a key). A token bound to a user may name only that user, which changes nothing; any other value, or any value from a credential that is not a token bound to a user, is `403`.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[str]` — Only runs with this status: today `RUNNING`, `COMPLETED`, `FAILED`, `CANCELLED` or `EXPIRED` (other values may be added). An unknown value is `400`.
    
</dd>
</dl>

<dl>
<dd>

**agent_id:** `typing.Optional[str]` — Only runs of this agent.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor: pass the `nextCursor` of the previous page; omit it for the first page. Opaque — echo it back unchanged.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of runs per page, 1-100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/vectros/agents/client.py">create_run</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a run of a stored agent and streams what it does as Server-Sent Events. The response is always `text/event-stream` once the run has started, whatever `Accept` you send (a request refused before the run starts is answered with JSON); its `X-Vectros-Run-Id` header names the run. The run's tool calls act as you, with your own permissions, and only through the tools the agent lists. On a prepaid account a run on a platform model reserves its budget from your inference balance when it starts and returns what its model calls did not use when it ends; a run of an agent with a `providerAlias` reserves nothing, and your provider bills you for its model calls. A fixed fee per run, tool calls and run time are billed separately, against your plan. Read each event's `type`; ignore types and fields you do not know; stop at the event with `terminal: true`. A stream that ends without one: read the run with `GET /v1/runs/{id}`. Closing the stream stops the run only on a best-effort basis. Requires the `runs:c` scope (a grant naming an agent, `runs:c:<agent>`, starts only that agent), and agent runs switched on for your tenant by an account owner.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, RunInput

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.agents.create_run(
    agent_id="agentId",
    input=RunInput(
        text="text",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_id:** `str` — The stored agent to run.
    
</dd>
</dl>

<dl>
<dd>

**input:** `RunInput` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Makes a retried start safe: 1 to 128 letters, digits, `.`, `_`, `:` or `-`. The same key with the same body never starts a second run; while the key is remembered (at least as long as a run can last) the retry is answered `409` `IDEMPOTENCY_IN_PROGRESS` naming the first run. The same key with a body that is not byte-for-byte identical is `422` `IDEMPOTENCY_KEY_REUSED`.
    
</dd>
</dl>

<dl>
<dd>

**agent_version:** `typing.Optional[int]` — The version to run; defaults to the latest.
    
</dd>
</dl>

<dl>
<dd>

**budget:** `typing.Optional[RunBudget]` 
    
</dd>
</dl>

<dl>
<dd>

**read_only:** `typing.Optional[bool]` — When `true`, every tool that would change data is refused in this run.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Connectors
<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">list_connectors</a>(...) -> ConnectorPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists your tenant's connectors, one page at a time. Requires a root API key or the provisioning capability. A credential confined to one app context lists only that context's connector.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.list_connectors()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — The `nextCursor` of the previous page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size, 1-100 (default 20).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">create_connector</a>(...) -> ConnectorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates the hosted MCP connector of one app context, through which an MCP client such as Claude reaches that context. Its users sign in through the context's active registered issuer, with the OAuth client you name in `idp`. An app context has at most one connector. Requires a root API key or the CLI bootstrap's provisioning capability; `posture: full`, or an allowlisted tool that writes data, requires a root API key. Available on the Pro plan and above.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, ConnectorIdpBody

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.create_connector(
    context_id="casework",
    name="Acme casework",
    idp=ConnectorIdpBody(
        type="oidc",
        oauth_client_id="0oa1b2c3d4e5f6g7h8i9",
        client_type="confidential",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**context_id:** `str` — The app context the connector serves. A context has at most one connector, and must have an active registered issuer.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The connector's name, 1-64 characters, with at least one visible character and no control characters or text-direction overrides. MCP clients show it to your users and to the model.
    
</dd>
</dl>

<dl>
<dd>

**idp:** `ConnectorIdpBody` 
    
</dd>
</dl>

<dl>
<dd>

**posture:** `typing.Optional[ConnectorRequestPosture]` — `readOnly` (the default) exposes only the tools that read data. `full` exposes every tool and requires a root API key.
    
</dd>
</dl>

<dl>
<dd>

**tool_allowlist:** `typing.Optional[typing.List[str]]` — More tools to expose beyond the posture, by name. Naming a tool that writes data requires a root API key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">get_connector</a>(...) -> ConnectorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a connector by its ID. Requires a root API key or the provisioning capability. A credential confined to one app context sees only that context's connector; any other reads as not found. With a root API key, a connector can take up to a second to be found by its ID right after it is created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.get_connector(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">update_connector</a>(...) -> ConnectorResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes a connector's name, status, posture, tool allowlist or sign-in settings; an omitted field is unchanged. Requires a root API key or the provisioning capability; `posture: full`, or an allowlisted tool that writes data, requires a root API key, as does enabling a connector that exposes such a tool, or changing its sign-in settings. In `idp`, an omitted field is unchanged; the identity provider's `type`, `mode` and `oauthClientId` cannot be changed yet. With a root API key, a connector can take up to a second to be found by its ID right after it is created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.update_connector(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The connector's name, 1-64 characters, with at least one visible character and no control characters or text-direction overrides.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ConnectorUpdateRequestStatus]` — `active` or `disabled`. A disabled connector refuses every request until it is made active again.
    
</dd>
</dl>

<dl>
<dd>

**posture:** `typing.Optional[ConnectorUpdateRequestPosture]` — `readOnly` or `full`. Setting `full` requires a root API key.
    
</dd>
</dl>

<dl>
<dd>

**tool_allowlist:** `typing.Optional[typing.List[str]]` — Replaces the list of tools exposed beyond the posture. An empty list clears it. Naming a tool that writes data requires a root API key.
    
</dd>
</dl>

<dl>
<dd>

**idp:** `typing.Optional[ConnectorIdpPatchBody]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">delete_connector</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a connector. Its URL stops working within a minute and its ID is never used again, so an MCP client that still lists it reaches nothing. Requires a root API key or the provisioning capability. With a root API key, a connector can take up to a second to be found by its ID right after it is created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.delete_connector(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">list_connector_sessions</a>(...) -> ConnectorSessionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the sessions a member has open through this connector: each is one sign-in from one MCP client, such as Claude. Newest first. A member can always list their own. Listing another member's requires a root API key, or the member-lifecycle capability in the connector's app context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.list_connector_sessions(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    user_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — The member whose sessions to list. Defaults to the member the credential is bound to; required for a root API key.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — The `nextCursor` of the previous page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size, 1-100 (default 20).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">delete_connector_sessions</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ends every session a member has open through this connector. Calling it again is harmless. A member can always disconnect their own sessions. Disconnecting another member's requires a root API key, or the member-lifecycle capability in the connector's app context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.delete_connector_sessions(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    user_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — The member whose sessions to end. Defaults to the member the credential is bound to; required for a root API key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">delete_connector_session</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ends one session: the MCP client's access stops at once and it must sign in again. A member can always disconnect their own sessions. Disconnecting another member's requires a root API key, or the member-lifecycle capability in the connector's app context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.delete_connector_session(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    session_id="5k2pXw9qLr7mNt3vB8yZcA",
    user_id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**session_id:** `str` — The session's ID.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — The member the session belongs to. Defaults to the member the credential is bound to; required for a root API key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">get_connector_sign_ins</a>(...) -> ConnectorSignInsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns when a sign-in through this connector was last sent to the identity provider, came back and completed, and when each kind of problem last happened, over the past 30 days. Use it to find out why members cannot sign in. It names no member. A time is recorded at most once a minute. Requires a root API key or the provisioning capability. A credential confined to one app context sees only that context's connector; any other reads as not found.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.get_connector_sign_ins(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">set_connector_idp_client_secret</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the client secret of the connector's OAuth client at your identity provider, for a connector whose `idp.clientType` is `confidential`. Vectros stores it encrypted, uses it when it calls your identity provider to sign your users in and to keep or end their sessions, and never returns it through the API. Setting it again replaces it. Requires a root API key or the provisioning capability; on a connector that exposes tools that write data, a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.set_connector_idp_client_secret(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
    client_secret="s3cr3t-from-your-idp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**client_secret:** `str` — The client secret of the connector's OAuth client at your identity provider: printable ASCII, no spaces, at most 1,024 characters. It is never returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.connectors.<a href="src/vectros/connectors/client.py">delete_connector_idp_client_secret</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes the connector's client secret at once. Until a new one is set, its users cannot sign in. Removing a secret that is not set succeeds. Requires a root API key or the provisioning capability; on a connector that exposes tools that write data, a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.connectors.delete_connector_idp_client_secret(
    connector_id="con_k5vxi3d2rmw7q4ztb6hnc2ljoy5pa3fe",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**connector_id:** `str` — The connector's ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Documents
<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">list_documents</a>(...) -> DocumentPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your documents, optionally filtered by folder (`folderId`), owner (`userId` or `scope`) and/or type (`type`). The response is a `{data, nextCursor}` envelope; pass `nextCursor` back as `startFrom` to fetch the next page. A page can hold fewer documents than `limit`, or none, while `nextCursor` is still set: keep paging until `nextCursor` is null. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.list_documents(
    user_id="550e8400-e29b-41d4-a716-446655440000",
    scope="group:eng-team",
    folder_id="f47ac10b-58cc-4372-a567-0e02b2c3d479",
    type="investigation_report",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Filter by owning user — the Vectros-assigned UUID of a user. To resolve from your own identifier, call GET /v1/users?externalId=.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Filter to documents carrying this scope value, in `namespace:value` form (a value is 1-128 chars: a letter or digit first, then letters, digits, `_` or `-`) — for example `group:eng-team`, `org:<id>`, or `client:<id>`. Resolve an entity's UUID from your own identifier via `GET /v1/entities/{namespace}?externalId=`.
    
</dd>
</dl>

<dl>
<dd>

**folder_id:** `typing.Optional[str]` — List only documents in this folder (the Vectros folder ID). Can be combined with the owner filters.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[str]` — List only documents of this type: the record type of the schema the document is bound to (the `typeName` that `GET /v1/schemas` shows). Documents with no schema never match. Can be combined with the other filters. 1 to 64 letters, digits, `_` or `-`: anything else is a `400`, and an empty value means no filter. The filter applies to each page as it is read, so pages can be short or empty until the listing is exhausted; to find documents of a type across a large collection, `POST /v1/search` with `typeName` is indexed.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of documents to return per page (1-100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">ingest_document</a>(...) -> DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a document from a raw text string and queues it for asynchronous indexing so it becomes searchable. Optionally supply an `externalId` to make the create idempotent — if a document of the same type with the same `externalId` already exists in your context, that existing document is returned unchanged instead of a duplicate being created. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing document was returned) tells the two apart. To overwrite an existing document's content instead of returning it unchanged, set `?upsert=true` (this also requires the `documents:u` scope). Requires the `documents:c` scope to create. Being returned the existing document on a collision is a read of that document's data and additionally requires the `documents:r` scope — a credential holding `documents:c` alone receives a `400` ("already exists") on collision instead of the document. Supplying `externalId` WITHOUT `schemaId` is refused (`400`) unless you also pass `confirmUntyped=true` — externalId uniqueness is scoped per schema, so omitting `schemaId` by mistake would otherwise silently create a separate untyped document instead of targeting the typed one you likely meant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.ingest_document()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `DocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a document with the same `externalId` already exists its content is overwritten (the submitted `payload`, `title`, and — when supplied — `text` are applied and the version is bumped) instead of being returned unchanged; the immutable `externalId` and the `indexMode` are never changed. `userId`, `scopes` and `folderId`, when you send them, are applied under the same rules as `PUT /v1/documents/{id}`. Defaults to `false`. Requires the `documents:u` scope in addition to `documents:c`.
    
</dd>
</dl>

<dl>
<dd>

**allow_clear:** `typing.Optional[bool]` — Only relevant with `?upsert=true`, which overwrites an existing document as a full replacement. If the submitted request omits (or sends as null) a stored field that a list or lookup response returns only as an indexed projection (a large document whose payload is stored externally), the overwrite is rejected unless you set `allowClear=true` to confirm that clearing those fields is intended. Use PATCH to update without clearing omitted fields. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**confirm_untyped:** `typing.Optional[bool]` — Required when the request supplies `externalId` but omits `schemaId`. Since externalId uniqueness is scoped per schema, an externalId-bearing request with no `schemaId` would otherwise silently land in a separate UNTYPED slot instead of the typed document the caller likely meant — pass `schemaId` to target the typed document, or `confirmUntyped=true` to confirm a genuinely untyped document is intended. Ignored (has no effect) when `schemaId` is supplied, or when `externalId` is omitted entirely. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">get_document</a>(...) -> DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single document by its ID, including its full structured payload. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.get_document(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">update_document</a>(...) -> DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces the mutable fields of a document. This is a full replacement of the payload — to merge fields instead, use PATCH. If you supply new `text`, the document body is re-ingested and re-queued for indexing. Requires the `documents:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.update_document(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `DocumentRequest` 
    
</dd>
</dl>

<dl>
<dd>

**allow_clear:** `typing.Optional[bool]` — A `PUT` is a full replacement: if the submitted request omits (or sends as null) a stored field that a list or lookup response returns only as an indexed projection (a large document whose payload is stored externally), the update is rejected unless you set `allowClear=true` to confirm that clearing those fields is intended. Use PATCH to update without clearing omitted fields. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">delete_document</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes the document and removes it from the search index. While its version history and its stored text or file are still kept, `POST /v1/documents/{id}/restore` can bring it back as a new document, without the values of its sensitive fields. The text or file is kept only for the recovery window (`recoveryWindowDays`, 35 days by default); after that, or without version history, or for a public-media document, the deletion cannot be undone. Requires the `documents:d` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.delete_document(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">patch_document</a>(...) -> DocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partially updates a document using an RFC 7386 JSON Merge Patch. The `payload` object is deep-merged: keys you send overwrite existing values (recursing into nested objects), a key set to `null` is deleted, and keys you omit are preserved — unlike PUT, which replaces the whole payload. Top-level fields (`title`, `folderId`, `schemaId`, `status`, `userId`, `scopes`) are set when present and left unchanged when omitted; sending a top-level field as `null` is rejected. Supplying `text` re-ingests the document body (same as PUT). Any other field except `expectedVersion` is rejected: `indexMode`, `externalId`, and `storeText` (text retention is fixed at ingest), which are immutable, and the fields only a response carries, such as `id` and `version`. The merged result is validated against the bound schema. Pass `expectedVersion` for optimistic concurrency (409 on conflict). Requires the `documents:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.patch_document(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**title:** `typing.Optional[str]` — Human-readable document title. Omit to leave the existing title unchanged.
    
</dd>
</dl>

<dl>
<dd>

**text:** `typing.Optional[str]` — Raw text content. Supply it to re-ingest and replace the stored text; omit it to leave the existing text unchanged. Refused with `400` on a document created by file upload.
    
</dd>
</dl>

<dl>
<dd>

**folder_id:** `typing.Optional[str]` — ID of the folder to place this document in. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**payload:** `typing.Optional[typing.Dict[str, typing.Any]]` — The document's structured data, as a flat key/value object. Deep-merged into the existing payload: keys you send overwrite existing values, a key set to `null` is deleted, and keys you omit are preserved. Omit the field entirely to leave the payload unchanged. A field the schema marks sensitive reads as `[redacted]` without the reveal scope: sent back as `[redacted]` on an update it keeps its stored value, and where there is no stored value it is refused with `400`.
    
</dd>
</dl>

<dl>
<dd>

**schema_id:** `typing.Optional[str]` — ID of a record schema to bind this document to. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Owning user ID. With an API key, sets the document's owner explicitly. With a scoped token the owning user is attributed by the server and cannot be changed; supplying one that conflicts is rejected. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `typing.Optional[typing.List[str]]` — The document's scope ownership, as `namespace:value` entries (at most 2 namespaces; a value is 1-128 characters, a letter or digit first then letters/digits/`_`/`-`) — the COMPLETE new selection when supplied (`[]` clears it to the private tier). Omit to leave ownership unchanged.
    
</dd>
</dl>

<dl>
<dd>

**expected_version:** `typing.Optional[int]` — Optimistic-concurrency token. Pass the `version` you last read to make this update conditional — rejected with `409 VERSION_CONFLICT` if the document changed since. Omit it to update whatever version is stored; an update that collides with another write to the same document while it is being applied is still rejected with `409 VERSION_CONFLICT`.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[DocumentPatchRequestStatus]` — Caller-controlled lifecycle status. `ARCHIVED` soft-retracts the document (pulled from search, kept and recoverable); `ACTIVE` restores it. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">lookup_documents</a>(...) -> DocumentLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds documents of a given type by field value. Supported fields: `externalId` (the document's first-class external identifier — no schema declaration required) and any field declared as a lookup field on the bound schema. A lookup on a sensitive field is rejected here because the value would appear in the URL query string; use POST /v1/documents/lookup (the request-body variant) for a sensitive field instead. `type`'s schema resolves with basedOn-aware shadowing: your own `userId`- or `scope`-owned variant if you have one, otherwise the shared base — for a scoped credential the owner is always your own token identity; `userId`/`scope` here only apply as an explicit owner selector for a root API key. Results are paginated: set `limit` for the page size and feed the returned `nextCursor` back as `startFrom` to fetch the next page. The response is a `{data, nextCursor}` envelope. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.lookup_documents(
    type="invoice",
    field="po_number",
    value="PO-1001",
    prefix="PO-2024",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
    user_id="550e8400-e29b-41d4-a716-446655440000",
    scope="org:6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — The document type to look up (the `type` of the bound schema).
    
</dd>
</dl>

<dl>
<dd>

**field:** `str` — The field to look up by. Use `externalId` to look up by the document's external identifier, or the name of any lookup field declared on the bound schema.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Exact value to match. Mutually exclusive with `from`/`to` and `prefix`. Rejected for a sensitive field — use POST /v1/documents/lookup so the value isn't exposed in the URL.
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Inclusive lower bound for a range lookup (requires `to`; range-enabled, non-sensitive fields only). Mutually exclusive with `value` and `prefix`.
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — Inclusive upper bound for a range lookup (requires `from`).
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` — Prefix to match for a prefix lookup (range-enabled string fields only). Mutually exclusive with `value` and `from`/`to`.
    
</dd>
</dl>

<dl>
<dd>

**sort_from:** `typing.Optional[str]` — Inclusive lower bound on the lookup field's sort key, narrowing a `value` match to documents at or after this point. Use with `value`; combine with `sortTo` to bound both ends. Give the bound in the same form as the sorted field's own values — epoch milliseconds when the lookup sorts by `createdAt` or `lastUpdated`. Documents with no value for the sorted field are never included in a bounded window.
    
</dd>
</dl>

<dl>
<dd>

**sort_to:** `typing.Optional[str]` — Inclusive upper bound on the lookup field's sort key, narrowing a `value` match to documents at or before this point. Use with `value`; combine with `sortFrom`.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of documents to return per page (1-100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[LookupDocumentsRequestOrder]` — Sort direction for the returned documents: `asc` (the default) or `desc`.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Root API key ONLY: resolve `type`'s schema as this user would (basedOn-aware shadowing) instead of the shared base — mirrors `GET /v1/schemas?recordType=`'s `userId` selector. Ignored for a scoped credential.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Root API key ONLY: resolve `type`'s schema as this scope would, as a single `namespace:value` entry — mirrors `GET /v1/schemas?recordType=`'s `scope` selector. Ignored for a scoped credential.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">lookup_documents_by_body</a>(...) -> DocumentLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Request-body equivalent of GET /v1/documents/lookup. Use this when looking up by a sensitive field: the value travels in the request body (and is blind-indexed server-side) instead of the URL query string, so it never lands in access, CDN, or proxy logs. The GET variant rejects `value` for a sensitive field and directs you here. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.lookup_documents_by_body(
    type="invoice",
    field="mrn",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — Document type to look up (the type defined by the bound schema).
    
</dd>
</dl>

<dl>
<dd>

**field:** `str` — The field to look up by. Use `externalId` to look up by the document's external identifier (no schema declaration required), or the name of any lookup field declared on the bound schema. For a sensitive field, this body variant is required (the GET variant rejects sensitive-field lookups).
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Exact value to match (equality mode). Mutually exclusive with `from`/`to` and `prefix`.
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Inclusive lower bound for a range lookup (requires `to`; non-sensitive, range-enabled fields only). Mutually exclusive with `value` and `prefix`.
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — Inclusive upper bound for a range lookup (requires `from`; mutually exclusive with `value` and `prefix`).
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` — Prefix to match for a prefix lookup (range-enabled string fields only). Mutually exclusive with `value` and `from`/`to`.
    
</dd>
</dl>

<dl>
<dd>

**sort_from:** `typing.Optional[str]` — Inclusive lower bound on the lookup field's sort key, narrowing a `value` match to documents at or after this point. Use with `value`; combine with `sortTo` to bound both ends. Give the bound in the same form as the sorted field's own values — epoch milliseconds when the lookup sorts by `createdAt` or `lastUpdated`. Documents with no value for the sorted field are never included in a bounded window.
    
</dd>
</dl>

<dl>
<dd>

**sort_to:** `typing.Optional[str]` — Inclusive upper bound on the lookup field's sort key, narrowing a `value` match to documents at or before this point. Use with `value`; combine with `sortFrom`.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` from the previous page to fetch the next page; omit it for the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of documents to return per page (1–100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[DocumentLookupRequestOrder]` — Sort direction for the returned results: `asc` (default) or `desc`.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Root API key ONLY: resolve `type`'s schema as this user would (basedOn-aware shadowing) instead of the shared base — mirrors `GET /v1/schemas?recordType=`'s `userId` selector. Ignored for a scoped credential, which always resolves via its own token identity.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Root API key ONLY: resolve `type`'s schema as this scope would (basedOn-aware shadowing), as a single `namespace:value` entry — mirrors `GET /v1/schemas?recordType=`'s `scope` selector. Ignored for a scoped credential.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">get_document_download_url</a>(...) -> DocumentDownloadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a short-lived signed link to the original uploaded file. Each fetch of the link counts the bytes it serves toward your data-out usage. Only available for file-backed documents (created via POST /v1/documents/upload); text-only documents return 400. For a document of a type with `fileProfile: PUBLIC_MEDIA`, the link is to a private copy of the processed image, whether or not the image is public. For an image, the uploaded file is deleted once the image is processed, and the processed image carries no location data. A private copy of the processed image is kept with the document and deleted with it. A rejected image has no download. An image still being processed has no download yet. A taken-down image has no download. Each of these answers `409` with `errorCode` `NO_DOWNLOAD_FOR_MEDIA`. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.get_document_download_url(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">get_document_text</a>(...) -> DocumentTextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the document's full text body when it is retained: always for text-ingested documents, and for file-uploaded documents unless they were uploaded with `storeText=false` (which discards the extracted text once indexing completes — the original file remains available via `GET /v1/documents/{id}/download`). Returns 404 when the document does not exist, its text was not retained, extraction has not yet completed, or no text could be extracted from its file (see the document's `extraction`). To read a long text in parts, pass `limit` (and `offset` from the second part on): offsets and lengths count Unicode characters (code points), `totalLength` is the length of the whole text, and `nextOffset` is where the next part starts, absent once the end is reached. Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.get_document_text(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Where the returned text starts, in Unicode characters (code points) from the start of the text. Defaults to 0. Pass the previous part's `nextOffset` to read on.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The most characters (code points) to return. Omit it to return the text from `offset` to the end.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">get_document_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (CREATE, UPDATE, DELETE) for a document. History is recorded only for documents bound to a schema that has audit history enabled (the default for typed documents); untyped documents have no version history. The response is a `{data, nextCursor}` envelope. Requires the `documents:r` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type. One exception: a credential that may update the item and has no reveal scope is not shown entries that changed only sensitive values. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.get_document_versions(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the document whose history you want.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor — pass the `nextCursor` returned by the previous page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">list_document_stored_copies</a>(...) -> StoredCopiesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the earlier copies of a document's text, or of its file, that storage still keeps, so that `POST /v1/documents/{id}/restore` can put one back: each with the `versionId` to restore it with, when it was stored, and until when it is kept (`availableUntil`: the time it was replaced plus the document's recovery window, `recoveryWindowDays`). A copy of data that was erased is never listed. Examines the document's newest 100 version-history entries (`truncated` says when there are more). Requires the `documents:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.list_document_stored_copies(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the document.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">restore_document_version</a>(...) -> DocumentRestoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Puts a document back to an earlier state from its version history: the state it had immediately before the change recorded by the version-history entry you name (`versionId`, from `GET /v1/documents/{id}/versions`). The document's `title`, `payload`, text and file are put back. The restore is an ordinary update: it is validated against the schema, checks unique fields, runs triggers and webhooks, writes a normal version-history entry (an update whose change reason names the entry restored from) and is charged as one update. A restore never changes a document's ownership, scopes, folder, schema or `externalId`. Sensitive fields are kept redacted in version history, so they cannot be restored: each keeps its current value and is listed in `notRestored`.

The earlier text and file are kept in storage only for the document's recovery window (`recoveryWindowDays`, 35 days by default); `GET /v1/documents/{id}/stored-copies` lists those still kept. When one is no longer kept it is listed in `notRestored`, or the request answers `410` when nothing else would change. An earlier file is processed as an upload of it: stored, its text extracted and indexed, and charged as an upload (`fileRestorePending`); the document's file is replaced when that completes. A public-media document's file is never restored.

A document that has been deleted can be restored too, while its version history is kept: omit `versionId` to restore it as it was when it was deleted. It comes back as a NEW document (`201`, `restoredFromId`), created in the same app context through the normal create path (a text document) or the upload path (a file document), with the owner, scopes and `externalId` its version history records, not the folder it was in (an entry written before 0.34.0 records an organization and a client in place of scopes: they come back as its `org:` and `client:` scopes); an item that had no owner records none, and that is set as for any create. Creating it for that owner must be allowed to you. Restoring it again from the same version returns the document already restored when it has an `externalId` (`200`; from another version, `409 RESTORED_FROM_ANOTHER_VERSION`); without one, each restore creates another copy, so send an `Idempotency-Key` to make a retry safe (short of a fault on our side right after the restore: a retry can then create a second copy). It requires the `documents:c` scope as well, and access to all of that type's data (a grant limited to some of it is not enough). A deleted public-media document cannot be restored (`409`, `PUBLIC_MEDIA_IMMUTABLE`).

Data that was erased (a right-to-erasure request, or a deleted app context or account) cannot be restored. Requires the `documents:r` and `documents:u` scopes. Only documents of a type with audit history enabled have version history. Restore follows the item too: any entry of the item's history can be restored by a caller who may write the item now; restoring a deleted item needs what its creation would.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.restore_document_version(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    idempotency_key="restore-8412",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the document to restore.
    
</dd>
</dl>

<dl>
<dd>

**request:** `VersionRestoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A restore repeated under the same key within 24 hours, by the same credential, receives the first attempt's response and writes nothing again, when that attempt succeeded or ended `RESTORED_ANSWER_INCOMPLETE` (also when it restored only part, listing the rest in `notRestored`: to try those again, use a new key); a refused attempt is not remembered. The body is compared byte for byte; the same key with a different request is `422`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.documents.<a href="src/vectros/documents/client.py">upload_document</a>(...) -> FileUploadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a file-based document by returning a short-lived presigned S3 PUT URL. Upload the file bytes directly to `uploadUrl`; the document is then automatically queued for text extraction and asynchronous indexing. Any type of file can be uploaded. Text is extracted only from document formats (plain text, CSV, TSV, Markdown, JSON, YAML, HTML, XML, PDF, RTF, Word, Excel, PowerPoint, Outlook messages, OpenDocument, EPUB, e-mail messages and mbox exports, WordPerfect, Visio, Publisher, OneNote and Apple iWork), and which format a file is in is decided from its content, not from `fileType`. Any other file (audio, video, images, archives such as zip) is stored and can be downloaded, but is not read: its `extraction.outcome` is `NOT_EXTRACTED`. The exception is a JPEG, PNG or TIFF image when `ocr` is `on`, which is read with OCR; each page read is charged on top of the upload. Nor is any other file over 51,000,000 bytes; above that size the request is refused unless the file's type, as given in `fileType` or inferred from the extension of `fileName`, is one text is never extracted from (see `size`). **Each upload is charged when its file arrives:** 0.1 credit for any file over 51,000,000 bytes, and for an image, audio or video file in a format the upload recognizes from its content (PNG, JPEG, GIF, TIFF, WebP, HEIC, HEIF, AVIF and Photoshop images; MP3 with an ID3 tag, WAV, FLAC, MIDI and M4A audio; MP4, QuickTime, M4V, 3GP, AVI, Matroska and WebM video, and other MP4-family containers). Any other file, including an image, audio or video file in another format (such as SVG or BMP), an archive, an executable or a file of unrecognized type, and an image for a document of a public-media type, costs 0.1 credit plus 0.02 credit for every started 1,000,000 bytes after the first (a 5,000,000-byte PDF or zip costs 0.18 credit). A re-upload is a new upload and is charged again. If the price of the declared `size` does not fit within your account's remaining credit limit for the month, this request is refused (`402`). If it no longer fits when the file arrives, the file is deleted without being processed and nothing is charged: the document's `indexFailure.code` is `SUBSCRIPTION_LIMIT_EXCEEDED`. Supplying an `externalId` makes this idempotent — re-initiating an upload with the same `externalId` re-issues a fresh presigned URL for the SAME existing document, targeting a newly-staged object rather than the document's current one — your PUT lands there first, and the document only adopts it once the upload is validated (so a re-upload inherently replaces the file body) rather than creating a duplicate. For a document of a public-media type the file is never replaced: while its upload is still pending, the same request issues a URL for the SAME object instead, and once the upload has arrived it is refused (`409`, errorCode `PUBLIC_MEDIA_IMMUTABLE`). An image uploaded as a document of a public-media type is re-encoded: to PNG when it has transparency, otherwise to JPEG, with its longest edge at most 2048 pixels; an animated GIF or WebP keeps only its first frame. The response's `created` field (and the HTTP status — 201 when a new document was minted, 200 when an existing one was matched) tells the two apart. With `?upsert=true`, the submitted `payload` and `fileName` (as the `title`) are also applied to the matched document (file-body divergence cannot be diffed at upload-init — the bytes have not arrived yet — so the re-upload itself replaces the body). Creating a NEW document requires the `documents:c` scope. Re-uploading over an EXISTING document overwrites (and re-indexes) its body, so it is an update: it requires the `documents:u` scope (as does `?upsert=true` for the metadata). **Your PUT to `uploadUrl` MUST send every header in the response's `requiredHeaders`, with its value unchanged** (`Content-Type` and `If-None-Match`; older clients read the latter from `requiredHeaderName` and `requiredHeaderValue`). Each is a signed part of the presigned request — the PUT never reaches this service either way, so neither failure uses this API's JSON error shape. Omitting one, or sending a different value, invalidates the request's signature and S3 rejects it with a 403 `SignatureDoesNotMatch`. Sending `If-None-Match: *` makes the URL single-use: `requiredHeaderName` is always `If-None-Match` and `requiredHeaderValue` is always `*` — a create, a recovery upload for a document whose earlier file is missing, and a re-upload ALL target a freshly-minted, never-written key (for a pending public-media document, its not-yet-written object), so the same S3 conditional-write precondition applies uniformly (S3's own documented conditional-write behavior): a replay after the object already exists (from your own completed PUT, or anyone else's) fails with `412 Precondition Failed`; a replay after the object was deleted and never re-created finds an absent key again and can succeed — single-use is a property of the object's existence, not a one-time token. **Either precondition can also fail with `409 Conflict` if your PUT genuinely races a concurrent delete on the same object.** Whichever of `412` or `409` you receive, the remedy is the same: call this endpoint again for a fresh URL rather than retrying the same PUT — a fresh call targets a new key (for a public-media document, see above), so it is never subject to whatever raced the previous one. Supplying `externalId` WITHOUT `schemaId` is refused (`400`) unless you also pass `confirmUntyped=true` — externalId uniqueness is scoped per schema, so omitting `schemaId` by mistake would otherwise silently create a separate untyped document instead of targeting the typed one you likely meant. **`size`, the exact length of the file in bytes, is required** (without it, `400` with errorCode `SIZE_REQUIRED`). The upload is bound: the file's media type and its length are part of `uploadUrl`'s signature, so a PUT with another `Content-Type` or another length is refused with `403 SignatureDoesNotMatch` before anything is stored. An empty file cannot be uploaded. For a public-media type, a `429` with errorCode `PUBLIC_MEDIA_BACKLOG_FULL` means too many images in this app context are waiting to be set on a record: set or delete some, then try again (no `Retry-After`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.documents.upload_document(
    file_name="patient_intake_2024_01_15.pdf",
    size=48213,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_name:** `str` — Original file name, including its extension. Becomes the document's `title`, which you can change later with an update.
    
</dd>
</dl>

<dl>
<dd>

**size:** `int` — The exact length of the file in bytes, at least 1. Required: without it the request is refused (`400`, errorCode `SIZE_REQUIRED`), so an empty file cannot be uploaded. The upload is bound: the file's media type and this length become part of `uploadUrl`'s signature, so the storage service refuses a PUT whose `Content-Type` differs from the one in the response's `requiredHeaders` or whose length differs from `size` (`403 SignatureDoesNotMatch`), before anything is stored. Send the exact number of bytes you will upload (in a browser, `File.size`); your HTTP client sets `Content-Length` from the body. A file can be at most 104857600 bytes (100 MiB). Text is extracted only from a file of at most 51000000 bytes (51 MB): above that, the file's type must be one text is never extracted from, such as an image, audio, video or an archive, and the file is stored without its text being extracted, except a TIFF image, which is read when `ocr` is `on`. The type is `fileType`, or, when `fileType` is omitted or `application/octet-stream`, the type inferred from the extension of `fileName`. A document format, or a type still unrecognized after that inference, is refused (`400`). For a document of a public-media type, at most 26214400 bytes (25 MiB), or less if the type sets a lower `maxBytes` (`400` `MEDIA_TOO_LARGE`).
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true` and a document with the same `externalId` already exists, apply the submitted `payload` and `fileName` (as the `title`) to that existing document (a metadata upsert) before re-issuing the presigned URL. The file body is replaced inherently by the re-upload; it cannot be diffed at upload-init. Defaults to `false`. Requires the `documents:u` scope in addition to `documents:c`.
    
</dd>
</dl>

<dl>
<dd>

**confirm_untyped:** `typing.Optional[bool]` — Required when the request supplies `externalId` but omits `schemaId`. Since externalId uniqueness is scoped per schema, an externalId-bearing request with no `schemaId` would otherwise silently land in a separate UNTYPED slot instead of the typed document the caller likely meant — pass `schemaId` to target the typed document, or `confirmUntyped=true` to confirm a genuinely untyped document is intended. Ignored (has no effect) when `schemaId` is supplied, or when `externalId` is omitted entirely. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**file_type:** `typing.Optional[str]` — Media type of the file being uploaded, as `type/subtype`. Any valid media type is accepted. It is stored lower case and without parameters (`text/plain; charset=utf-8` is stored as `text/plain`), and when it is omitted or `application/octet-stream` it is inferred from the extension of `fileName`. `uploadUrl` is signed for this type in its stored form, and your PUT must send it as given in the response's `requiredHeaders`. For a document of a public-media type it must be a type that document type accepts. Whether text is extracted is decided from the file's content (see `detectedType` on the document). Over 51000000 bytes this type also decides whether the upload is accepted: see `size`.
    
</dd>
</dl>

<dl>
<dd>

**index_mode:** `typing.Optional[FileUploadRequestIndexMode]` — Indexing strategy applied after the file is processed and its text is extracted. `HYBRID` runs both BM25 keyword and dense-vector semantic indexing (recommended). `SEMANTIC` indexes only as dense vectors. `TEXT` indexes only with BM25. `NONE` is store-only (archival): the file is still uploaded and its text extracted, but it is not search-indexed — retrievable by id/download and structured-field lookup only. Optional: omit to inherit the bound schema's default index mode. If neither this field nor the schema specifies one, the request is rejected. When both are set, this per-file value wins.
    
</dd>
</dl>

<dl>
<dd>

**store_text:** `typing.Optional[bool]` — Whether the text extracted from this file is retained after indexing. Defaults to true: the extracted text stays retrievable via `GET /v1/documents/{id}/text` and usable by `POST /v1/documents/{id}/ask`. Set false to discard the extracted text once indexing completes: the original file download is unaffected, but `/text` returns 404 and `/ask` returns 409 for the document. Indexed text stays searchable, but a later re-index, for example after an edit, has to read it from the original file again; if it cannot be read, search stops finding it, unless the edit changed only the title. Keep the default if the text must stay searchable. Reading scanned pages and images with OCR (`ocr`) needs `true`. Fixed at ingest time: it cannot be changed later, and a re-upload to the same document keeps the original choice.
    
</dd>
</dl>

<dl>
<dd>

**ocr:** `typing.Optional[FileUploadRequestOcr]` — Whether scanned pages and images in this file are read with OCR: `on` or `off`. With `on`, a scanned PDF or a JPEG, PNG or TIFF image is read as text; in a PDF that has text on some pages, only the scanned pages are read. There, a page counts as scanned when it has almost no text of its own and an image covers at least half of it, so a full-page photo is read too. At most 500 pages are read with OCR for each document, and a JPEG or PNG over 10485760 bytes (10 MiB) is not read. Each page read is charged, blank pages included. Omit to use the document type's `ocr`. When the type sets none, the default is `on` for a document that is indexed and `off` when `indexMode` is `NONE`; set `on` there to get the text without making the document searchable. The default, or the type's `on`, becomes `off` when `storeText` is `false`, or when the document has too many filterable fields to add the OCR ones; asking for `on` in those cases is refused (`400`). Always `off` for a document of a public-media type. Fixed once the document is created: a re-upload to the same document keeps the original choice.
    
</dd>
</dl>

<dl>
<dd>

**folder_id:** `typing.Optional[str]` — ID of the folder in which to place this document. Omit to use your context's default root folder.
    
</dd>
</dl>

<dl>
<dd>

**payload:** `typing.Optional[typing.Dict[str, typing.Any]]` — The document's structured data, as a flat key/value object. When `schemaId` is set, declared fields are validated against the schema and its lookup fields become directly queryable (matching record and text-ingest behavior); undeclared keys pass through as free-form and are searchable via the `filters` parameter on `POST /v1/search`. A field the schema marks sensitive reads as `[redacted]` without the reveal scope: sent back as `[redacted]` on an update it keeps its stored value, and where there is no stored value it is refused with `400`.
    
</dd>
</dl>

<dl>
<dd>

**schema_id:** `typing.Optional[str]` — Optional ID of a record schema to bind this document to. When set, the document's `payload` is validated against the schema and its lookup fields become directly queryable (matching record and text-ingest behavior).
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Owning user ID — the Vectros-assigned UUID of a user in your account. Optional. With an API key, sets the document's owner explicitly. With a scoped token the owning user is attributed by the server from your credential and cannot be set to a different user; supplying one that conflicts is rejected. When the upload names an existing document by `externalId`, `userId` must be the document's own user or be omitted: a different value is refused with `400`.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `typing.Optional[typing.List[str]]` — The document's scope ownership, as `namespace:value` entries (at most 2 namespaces) — for example `["org:6ba7b810-9dad-11d1-80b4-00c04fd430c8", "group:eng-team"]`. `org` and `client` are reserved namespace names, registered like any other; others are namespaces you registered yourself (lowercase, 2-32 chars). A `value` is 1-128 characters: a letter or digit first, then letters, digits, `_` or `-`. Resolve a namespace's UUID from your own identifier with `GET /v1/entities/{namespace}?externalId=`. When supplied, this is the document's COMPLETE scope declaration: each entry must fall inside the `data_scope` of a single clause of your credential that also grants this write — your identity supplies the DEFAULT value when you state none, it does not limit which value you may state. An empty array creates a document owned by the calling user alone (the private tier), and requires a credential whose identity carries a user. When the upload names an existing document by `externalId`, `scopes` must be the document's own scopes or be omitted: a different value is refused with `400`, and a new upload never changes a document's scopes. Omit the field to inherit the token's full identity — the default. Filter lists by these values with `?scope=`.
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Stable, caller-supplied identifier for this document. Optional. Immutable after create. Unique within your context among documents of the same type (untyped documents share one set of their own): initiating an upload again with the same `externalId` and type returns the same document plus a fresh presigned URL (idempotent — no duplicate), and it is the key other records use to reference this one. Max 256 characters. Matched exactly, case included: `Ab-1` and `ab-1` are different values, and nothing is trimmed, so lowercase a human-typed value such as an email address before using it here.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Identity
<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">list_entities</a>(...) -> EntityPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of entities in a namespace. Filter by `userId` (entities owned by a user), by `externalId` (exact lookup by your own identifier), or by `scope` (`scope=<namespace>:<value>` — entities that have that value as a parent, e.g. `scope=org:6ba7...`). Naming this namespace's own name in `scope` resolves the entity itself (`scope=team:6ba7...` on `/v1/entities/team` returns that team), since an entity is always in its own scope. `userId` and `scope` can be combined to narrow on both dimensions at once; `externalId` identifies a single entity and cannot be combined with either. Requires the `entities:r:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.list_entities(
    namespace="team",
    context_id="myapp",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The entity namespace.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Which app context to read from. **Required when the namespace is context-placed** and rejected otherwise: a tenant-placed namespace's entities are shared by every context, so there is nothing to name. A context-placed namespace's entities belong to exactly one context and are invisible from the others — the same `externalId` may name a different entity in each. A context-confined credential may only name its own context.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Return only entities owned by this user (Vectros user ID).
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Look up an entity by your own identifier. Returns a list with the single match, or empty.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Filter by parent edge as `<namespace>:<value>` (e.g. `org:6ba7...`). Matches any of the entity's parents, not just its first. Naming this route's own namespace resolves the entity itself.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[str]` — Schema record type whose lookup fields you want to query. Supply with `field` and one lookup mode (`value`, `from`/`to`, or `prefix`).
    
</dd>
</dl>

<dl>
<dd>

**field:** `typing.Optional[str]` — The schema-declared lookup field to filter on. Supply with `type` and one lookup mode.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Exact value to match for `field` (equality). Not allowed for a sensitive field — use `POST /v1/entities/{namespace}/lookup`.
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Inclusive lower bound for a range lookup (requires `to`; range-enabled fields).
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — Inclusive upper bound for a range lookup (requires `from`).
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` — Match all values of `field` starting with this prefix (range-enabled string fields).
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListEntitiesRequestOrder]` — Sort direction by the field's value for a `type`/`field` lookup: `asc` (ascending, the default) or `desc`. Lookup mode only — listing by namespace, `userId`, `scope`, or `externalId` does not take a sort direction and rejects this parameter.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum entities per page (1-100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">create_entity</a>(...) -> EntityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new entity in the given namespace. This call is idempotent on `externalId` within the namespace: if an entity with the same `externalId` already exists, the existing record is returned instead of creating a duplicate (`created: false`, HTTP 200). To overwrite an existing entity's content instead of returning it unchanged, set `?upsert=true` (also requires the `entities:u:<namespace>` scope). The namespace must be entity-backed (`org`/`client`, or registered via `POST /v1/namespaces`). Requires the `entities:c:<namespace>` scope to create. Being returned the existing entity on a collision is a read of that entity's data and additionally requires the `entities:r:<namespace>` scope — a credential holding `entities:c:<namespace>` alone receives a `400` ("already in use") on collision instead of the entity.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.create_entity(
    namespace="team",
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The entity namespace.
    
</dd>
</dl>

<dl>
<dd>

**request:** `EntityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, overwrite an existing entity's mutable fields instead of returning it unchanged. A re-applied upsert whose content matches is a no-op (no version bump, no charge), with one exception: when you send a value for a sensitive field without the `entities:s:<namespace>` scope, it is always an ordinary update (charged, one more version). To avoid that, send the field back as `[redacted]`, which keeps the stored value. Requires the `entities:u:<namespace>` scope in addition to `entities:c:<namespace>`.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Which app context owns the new entity. **Required when the namespace is context-placed** and omitted otherwise: a tenant-placed namespace's entities are shared by every context, so supplying one is rejected. A context-confined credential may only name its own context. An entity's context is fixed at creation and cannot be changed afterwards.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">get_entity</a>(...) -> EntityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single entity by its namespace and Vectros-assigned ID. Requires the `entities:r:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.get_entity(
    namespace="team",
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The entity namespace.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The Vectros-assigned ID (UUID) of the entity.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Which app context to read from. **Required when the namespace is context-placed** and rejected otherwise: a tenant-placed namespace's entities are shared by every context, so there is nothing to name. A context-placed namespace's entities belong to exactly one context and are invisible from the others — the same `externalId` may name a different entity in each. A context-confined credential may only name its own context.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">update_entity</a>(...) -> EntityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the mutable fields of an entity. Omitted fields are preserved (a null value does not clear a field), and the `payload` object is replaced in full when supplied. Providing `scopes` replaces the entity's parent edges. Supplying a different `externalId` re-points the entity's identifier; it must still be unused in this namespace and app context. Requires the `entities:u:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.update_entity(
    namespace="team",
    id="id",
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The entity namespace.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `EntityRequest` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Which app context to read from. **Required when the namespace is context-placed** and rejected otherwise: a tenant-placed namespace's entities are shared by every context, so there is nothing to name. A context-placed namespace's entities belong to exactly one context and are invisible from the others — the same `externalId` may name a different entity in each. A context-confined credential may only name its own context.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">delete_entity</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes an entity. This action cannot be undone. Requires the `entities:d:<namespace>` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.delete_entity(
    namespace="team",
    id="id",
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The entity namespace.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Which app context to read from. **Required when the namespace is context-placed** and rejected otherwise: a tenant-placed namespace's entities are shared by every context, so there is nothing to name. A context-placed namespace's entities belong to exactly one context and are invisible from the others — the same `externalId` may name a different entity in each. A context-confined credential may only name its own context.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">lookup_entities</a>(...) -> EntityPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Looks up entities in a namespace by a schema-declared field value, with the criteria in the request body instead of the URL. Use this for a sensitive field: the value travels in the body and never appears in the URL. Body equivalent of the `type`/`field`/`value` lookup on `GET /v1/entities/{namespace}`, which rejects sensitive-field values and directs you here. Requires the `entities:r:<namespace>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.lookup_entities(
    namespace="team",
    context_id="myapp",
    type="person_v1",
    field="ssn",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The entity namespace.
    
</dd>
</dl>

<dl>
<dd>

**request:** `IdentityLookupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Which app context to read from. **Required when the namespace is context-placed** and rejected otherwise: a tenant-placed namespace's entities are shared by every context, so there is nothing to name. A context-placed namespace's entities belong to exactly one context and are invisible from the others — the same `externalId` may name a different entity in each. A context-confined credential may only name its own context.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">get_entity_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes made to an entity, newest first. Sensitive field values are redacted when an entry is written; an entry stored without that redaction (if the schema declared the field sensitive after the entry was written) has them masked when served, unless your credential may reveal them. Requires the `entities:r:<namespace>` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type. One exception: a credential that may update the item and has no reveal scope is not shown entries that changed only sensitive values. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.get_entity_versions(
    namespace="team",
    id="id",
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The entity namespace.
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` — The Vectros-assigned ID (UUID) of the entity.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — Which app context to read from. **Required when the namespace is context-placed** and rejected otherwise: a tenant-placed namespace's entities are shared by every context, so there is nothing to name. A context-placed namespace's entities belong to exactly one context and are invisible from the others — the same `externalId` may name a different entity in each. A context-confined credential may only name its own context.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor from a previous page's `nextCursor`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">get_namespace</a>(...) -> NamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single scope-namespace registration by name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.get_namespace(
    namespace="team",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The namespace name.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — An app context to resolve this namespace for — its own registration if it has one, else the tenant-wide one. Omit for the tenant-wide registration only.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">update_namespace</a>(...) -> NamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the mutable fields of a registered namespace: `entityBacked`, `defaultSchemaId`, `specificityRank`, and its membership declaration (`membershipRecordType`, `membershipTargetField`, `membershipContextId`, `membershipLevelField`, `membershipLevels`). A field absent from the request is left unchanged. Validation runs on the resulting declaration, so a request that supplies only `membershipLevels` is accepted when the registration already declares the other membership fields, and one that would leave `membershipRecordType` or `membershipTargetField` set without the other, or, on a tenant-wide namespace, any of `membershipRecordType`, `membershipTargetField` and `membershipContextId` set without all three, is refused. The namespace name and its `contextId` (which row is selected) are both immutable. Requires a root API key, with one exception: a CLI bootstrap credential may add membership levels. Besides `namespace`, it may send only `membershipLevels`, on a namespace that already declares levels, keeping every existing level spelled exactly as it is; a list that adds nothing changes nothing. It cannot add back a level that a root API key removed. On a tenant-wide namespace this is allowed only when its membership records are kept in the credential's own app context. Removing or renaming a level, or changing any other field, needs a root API key. `org` and `client` are updatable like any other namespace, with no reserved-built-in exception.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.update_namespace(
    namespace_="team",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The namespace name.
    
</dd>
</dl>

<dl>
<dd>

**request:** `NamespaceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context that owns this registration. Omit for the tenant-wide registration.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">delete_namespace</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a registered scope namespace. Requires a root API key. `org` and `client` are deletable like any other namespace — there is no reserved-built-in exception. A namespace that still has entities cannot be deleted (409) — delete its entities first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.delete_namespace(
    namespace="team",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace:** `str` — The namespace name.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context that owns this registration. Omit for the tenant-wide registration.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">list_namespaces</a>(...) -> NamespacePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the scope namespaces registered in your account. Returns a `{data, nextCursor}` envelope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.list_namespaces()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor from a previous page's `nextCursor`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum registrations per page (1-100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — List one app context's OWN registrations instead of the tenant-wide ones. Omit for the tenant-wide registrations only — a context's own registrations are never mixed into the unfiltered listing.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">register_namespace</a>(...) -> NamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Registers a new scope namespace and declares whether its values resolve to identity entities (`entityBacked`). Also requires `specificityRank`, an explicit, account-unique position in the specificity order used to break recordType schema-resolution ties. Requires a root API key or one of the CLI bootstrap's two provisioning capabilities — never an ordinary grantable scope. A bootstrap credential's registration is confined to its own app context UNLESS it additionally holds the tenant-wide namespace-provisioning capability and `contextId` is omitted, in which case it may register a TENANT-WIDE namespace (visible to every context). `org` and `client` are reserved names, registered the same way as any other namespace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.register_namespace()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `NamespaceRequest` 
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `typing.Optional[str]` — The app context to own this registration. Omit for a TENANT-WIDE registration visible to every context. A context that does not exist answers `404`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">list_users</a>(...) -> UserPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of the users in your account. Pass `externalId` to look up a single user by your own identifier. To filter on schema-declared lookup fields, supply `type` and `field` together with one lookup mode: `value` (exact match), `from`+`to` (range), or `prefix`. Requires the `users:r` scope. A context-confined credential only sees users who hold an access profile in the credential's own app context — others are silently absent from the page, not an error.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.list_users(
    external_id="usr_12345",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
    type="person_v1",
    field="team",
    value="engineering",
    prefix="eng",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Look up a single user by your own `externalId`. Returns a one-element list, or an empty list if no match. Cannot be combined with the `type`/`field`/`value` lookup parameters.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of users to return per page (1–100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[str]` — The schema record type whose lookup fields you are querying (the schema's declared record type, not the user's `HUMAN`/`SERVICE` kind). Must be supplied together with `field` and exactly one lookup mode (`value`, `from`+`to`, or `prefix`).
    
</dd>
</dl>

<dl>
<dd>

**field:** `typing.Optional[str]` — The lookup field to filter on. Must be declared as a lookup field on the schema named by `type`. Supplied together with `type` and one lookup mode.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Exact value to match for `field`. Cannot be combined with `from`/`to` or `prefix`. Not allowed for a sensitive (blind-indexed) field on this endpoint; use POST /v1/users/lookup instead, which keeps the value out of the URL.
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Inclusive lower bound for a range lookup. Requires `to`, and is only valid on non-sensitive fields declared with range support. Cannot be combined with `value` or `prefix`.
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — Inclusive upper bound for a range lookup. Requires `from`.
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` — Prefix to match. Only valid on string fields declared with range support. Cannot be combined with `value` or `from`/`to`.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListUsersRequestOrder]` — Sort direction for the matched users: `asc` (ascending, the default) or `desc` (descending).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">create_user</a>(...) -> UserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a user identity in your account. The operation is idempotent on `externalId`: if a user with the same `externalId` already exists, the existing record is returned instead of creating a duplicate. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing user was returned) tells the two apart. To overwrite an existing user's mutable fields (email, status, payload, schema binding) instead of returning it unchanged, set `?upsert=true` (this also requires the `users:u` scope). Requires the `users:c` scope to create. Being returned the existing user on a collision is a read of that user's data and additionally requires the `users:r` scope — a credential holding `users:c` alone receives a `400` ("already exists") on collision instead of the user. A context-confined credential additionally receives the collision echo (or, with `?upsert=true`, is allowed to overwrite) only when the colliding user holds an access profile in the credential's own app context — a cross-context collision otherwise gets the same uniform `400` instead of the other context's user data. One narrow exception on the plain (non-upsert) echo only: the CLI's no-code bootstrap credential can be echoed a colliding user across app contexts, needed for a blueprint to idempotently re-apply against a service principal it provisioned in a non-default context; this does not extend to `?upsert=true`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.create_user()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `UserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a user with the same `externalId` already exists its mutable fields (email, status, payload, schemaId) are updated to the submitted values instead of being returned unchanged; the immutable `externalId` and `type` are never changed, `email` cannot be changed while an invitation to that user is still outstanding, and a user whose invitation has not been accepted cannot be set to `ACTIVE`. A re-applied upsert whose content matches is a no-op (no version bump, no charge), with one exception: when you send a value for a sensitive field without the `users:s:<schemaType>` scope, it is always an ordinary update (charged, one more version). To avoid that, send the field back as `[redacted]`, which keeps the stored value. Defaults to `false`. Requires the `users:u` scope in addition to `users:c`. A context-confined credential attempting to overwrite a user outside its own app context receives the uniform `400` ("already exists") rather than the overwrite.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">get_user</a>(...) -> UserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single user by its Vectros-assigned ID. Requires the `users:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.get_user(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">update_user</a>(...) -> UserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates mutable fields on an existing user (such as email, status, payload, or schema binding). The `type` field is immutable after creation, and `email` cannot be changed while an invitation to that user is still outstanding — revoke the invitation, or invite the new address instead. This endpoint also activates an invited user: a PUT that moves a PENDING user to ACTIVE and carries `inviteToken`, `externalSubject`, and `emailVerifiedAttestation=true` completes the invitation. **`externalSubject` set this way is NOT an authentication binding and does not enable sign-in anywhere** — not the Vectros developer portal, not any other Vectros app, and not `/v1/auth/token/exchange` either; both are granted only by the invitee authenticating themselves. A subject stored through `PUT /v1/users/{id}` does not make the person a member of your account: it is ignored for the tenant claims in sign-in tokens, the developer portal's memberships list and tenant switching, and an ownership transfer. To give such a person access, delete the user and invite them again; accepting the invitation binds the subject and counts it. If the invitee needs access to the developer portal or another Vectros app, send them the invitation link and let them accept it directly. If the invitee needs to sign in via token exchange, have them redeem `inviteToken` themselves at `/v1/auth/token/exchange` with their own credential — Vectros verifies it there and computes its own value for this field from the verified credential. The value you send here is stored exactly as-is, with no normalization, and does NOT automatically match or deduplicate against what a later token-exchange sign-in computes for the same real-world identity. Call this endpoint directly only if you run your own backend and want Vectros to record which of your own users a given account corresponds to — treat this field as informational for that purpose, not as a way to pre-authorize sign-in. Requires the `users:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.update_user(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the user.
    
</dd>
</dl>

<dl>
<dd>

**request:** `UserRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">delete_user</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a user identity. This cannot be undone. If the user is a pending invitation, the associated access profile created for that invitation is also removed. Requires the `users:d` scope. Deleting your account's last OWNER is refused (409) — an account must always retain at least one owner. Called by a context-confined credential, deletion is also refused (409) when the user holds access in an app context other than the caller's own — remove the user from the caller's own context first, or use a credential with cross-context reach.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.delete_user(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">lookup_users</a>(...) -> UserPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Looks up users by a schema lookup field, with the query criteria carried in the request body rather than the URL. Use this when looking up by a sensitive (blind-indexed) field: the value is blind-indexed server-side and never appears in the URL, request logs, or proxies. The query semantics are identical to the GET /v1/users lookup, which rejects sensitive-field values and directs you here. Returns a page in the `{data, nextCursor}` envelope. Requires the `users:r` scope. A context-confined credential only sees users who hold an access profile in the credential's own app context — others are silently absent from the page, not an error.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.lookup_users(
    type="person_v1",
    field="ssn",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `IdentityLookupRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">user_exists_by_email</a>(...) -> UserExistsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Answers "does a user with this email hold an ACTIVE access profile in this app context" — a narrow existence check, not a general lookup. `exists` is false for a member whose access to this context has been suspended, not only for a member who was never granted it. The answer is scoped to the `contextId` you supply: it does not reveal whether the email exists elsewhere in your tenant or account, only whether it belongs to an active member of the named context. Returns `{exists, userId, status}` — never the full user record — so a caller asking "does X exist" cannot receive that user's payload/schema binding/etc. as a side effect. Useful for resolving an email you were handed (for example, by an org-admin adding an existing member to another org) to a `userId`, without paging through the full context membership. Requires the `users:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.user_exists_by_email(
    email="user@example.com",
    context_id="myapp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `str` — The email address to check. Matched case-insensitively.
    
</dd>
</dl>

<dl>
<dd>

**context_id:** `str` — The app context to check membership in. A context-confined credential (a scoped token or key bound to one context) may only name its own bound context — naming any other context is rejected with a uniform 403, before the existence check runs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.identity.<a href="src/vectros/identity/client.py">get_user_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes to a user, most recent first, including after the user has been deleted. Identity history is always recorded. Post-delete, this is readable by an account-level (root) API key only — a context-confined credential 404s after the delete, the same response it would get for a nonexistent id. Sensitive field values are redacted when an entry is written; an entry stored without that redaction (if the schema declared the field sensitive after the entry was written) has them masked when served, unless your credential may reveal them. A credential that may update users and has no reveal scope is not shown entries that changed only sensitive values. Returns a page in the `{data, nextCursor}` envelope. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null. Requires the `users:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.identity.get_user_versions(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the user.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` value returned by the previous page to fetch the next page; omit it to start from the most recent versions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compliance
<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">create_erasure_request</a>(...) -> ErasureRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submits an erasure request for a single end-subject (a user, or an identity entity in any namespace). Erasure deletes the records, documents, folders and record schemas the subject solely owns across the declared contexts (and, for a user, its access profiles there), plus its identity and lookup rows when all contexts are covered. A folder that still holds, or a schema that is still used by, something the erasure does not delete is kept and still names the subject. Rows co-owned with another owner scope or principal are kept, except a record or document whose schema's `erasedWith` lists the subject's dimension (`userId` or `scope:<namespace>`), which is deleted; read-access log entries are not erased. Each record or document the erasure deletes, and the user or entity itself when it is deleted, is charged like any other delete. Deleting a folder or schema this way is not charged. The request is asynchronous: it returns 202 with a `requestId`; poll `GET /v1/erasure-requests/{id}` until the job completes to obtain the result summary. Requires a root API key — a scoped credential is rejected with 403.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.create_erasure_request(
    idempotency_key="erase-8412",
    subject_type="user",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subject_type:** `str` — The kind of end-subject to erase: `user` for a person, or an entity-backed namespace such as `org` or `client`, including one you registered with `entityBacked` set. A namespace without entities is a label on rows, never a subject: a request naming one is refused with 400.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A request repeated under the same key within 24 hours, by the same credential, receives the first attempt's response, with the same `requestId`, and starts no second erasure; a refused attempt is not remembered. An erasure that was accepted and later ended `failed` needs a new key to be requested again. In the rare case that our servers stop just after accepting the first request, a repeat can start a second job. Nothing is deleted or charged twice. The body is compared byte for byte; the same key with a different request is `422`.
    
</dd>
</dl>

<dl>
<dd>

**subject_id:** `typing.Optional[str]` — The platform id of the subject to erase (the Vectros-assigned id returned when the subject was created). Provide exactly one of `subjectId` or `externalId`.
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Your own externalId for the subject, as an alternative to `subjectId`. Provide exactly one of `subjectId` or `externalId`.
    
</dd>
</dl>

<dl>
<dd>

**context_scope:** `typing.Optional[typing.List[str]]` — The contexts in which to erase the subject. As the data controller, you declare the blast radius: each listed context is erased independently and reported separately on the certificate. Omit it to erase in every context of your account: every context is swept, whether or not the subject holds data in it. An empty list or null is refused with 400. Any context you do not list is left untouched, including the subject's access grants there, and managing that residual data is your responsibility. Every listed context must exist in your account: a `contextScope` that names a context that does not exist is rejected with 400 before anything is erased. A row in a listed context that is co-owned with another owner scope or principal is kept, not erased, and counted as `sharedRowsSkipped`, unless it is a record or document whose schema's `erasedWith` lists the subject's dimension (`userId` or `scope:<namespace>`): that row is erased. The subject's identity (its user or entity record) is account-wide rather than per-context, so it is deleted only when the request covers every context of your account, by omitting `contextScope` or by listing them all; the one exception is an entity that belongs to a single context (a context-owned namespace), which is deleted when that context is listed. A request that lists only some contexts leaves the identity in place and sets `identityRetained` on the certificate, so you can send further requests for the remaining contexts; send one without `contextScope` to finish and delete the identity.
    
</dd>
</dl>

<dl>
<dd>

**audit_disposition:** `typing.Optional[ErasureRequestAuditDisposition]` — How to handle the subject's audit and version-history trail. This governs only the audit data — which of the subject's records and documents are erased does not depend on it. `retain-redacted` (the default) keeps the compliance audit trail with sensitive data redacted. `purge` additionally hard-removes the audit history of the subject's erased data, including the subject's own identity history and the audit payloads in secondary storage for that data. `purge` works for every subject type: `user` or an entity-backed namespace. It never removes the history of an item that was retained because another principal also owns it. `purge` finds history through every owner each version carried when it was written, so it is a primitive, not a completeness guarantee: versions written while a row belonged to a different owner are not found, and the history of an already-deleted row that another owner shared is removed together with the erased owner's. The request completes only when those audit records and payloads are gone; a payload delete that cannot complete is retried and raised to Vectros operations, and the request does not complete until it has worked. `purge` is subject to your own legal-retention obligations; it does not consult a retention setting.
    
</dd>
</dl>

<dl>
<dd>

**retained_rows:** `typing.Optional[ErasureRequestRetainedRows]` — What to do with the rows this request keeps because another owner also owns them. `keep` (the default) leaves them unchanged, so they still name the subject as an owner. `clearAttribution` removes the subject as an owner, so a lookup by the subject no longer finds them. Choose before you erase: after the subject's identity is deleted, you can no longer send a request to clear these rows. The content of a kept row is not changed, and its version history is kept, so either can still name the subject. Clearing a row is an update: it is recorded in the row's version history and can run your update triggers. It also changes who can reach the row, which then has no owner in that dimension. A credential whose `dataScope` lists `null` for that dimension, or whose `*` rule did not match only because of the subject's value, can then read the row (search included) and, if its scope allows, change it. A credential that needs an owner there no longer matches. Two kinds of row are not cleared and still name the subject: a row whose only other owner is erased or being erased too (`retainedRowsOtherOwnerErased`), and a row that could not be updated. A folder that only the subject owns and that is kept because it is not empty (`foldersKeptNotEmpty`) is not cleared either. A record schema that only the subject owns stays as well if something the erasure does not delete still uses it (`schemasKeptInUse`). Clearing a record or document is charged at the usual write fee for an update. A searchable one is also indexed again at the usual indexing fee. The usual charges also apply to any webhook deliveries and trigger scripts that clearing sets off, and to storing any version history entry it adds. Clearing a folder or schema has no write fee.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">get_erasure_request</a>(...) -> ErasureRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Polls an erasure request by id. While the job is still running this returns its status only; once it completes, the response also includes the result summary (which contexts were swept, per-context deletion counts, whether the identity was kept, and reports of dangling references and of the shared rows that were kept). Requires a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.get_erasure_request(
    id="er_550e8400e29b41d4a716446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the erasure request to poll, as returned when the request was submitted.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">create_export</a>(...) -> ExportRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts an asynchronous export of one environment's data, that of the API key's tenant (live or test; export each separately): every app context in it and its tenant-wide data (users, identity namespaces and entities, identity providers), or only the contexts you list in `contextScope`. Rows are written as gzipped NDJSON in the shape the API returns them, with your uploaded files and the text of documents created from text, in tar volumes, plus a `manifest.json` listing every file with its SHA-256. Version history is not exported. Sensitive field values are masked unless you set `revealSensitive`; an export that reveals them is recorded in the read-access log. Poll `GET /v1/admin/export/{id}` for the result. An export is not a point-in-time copy: rows written while it runs may or may not be in it. Exports are charged by size when they complete, and each download of a volume or the manifest as data-out, by the bytes it served. One tenant or context export runs at a time in each environment, and one subject export at a time per person; each kind has its own daily number for each environment, and every export a size limit, set by your plan; an export still running 2 days after it was accepted fails. With `scope: subject` it exports one person's data: every record, document and folder whose `userId` or `scopes` name the person, including rows they share with others, in every context or the ones you list, plus their identity row, a user's access profiles, and the ids of the rows that reference them. Configuration is not in a subject export. A person named only inside a field's value, not in `userId` or `scopes`, is not found. Optionally, `includeTypes` limits an export to the records and documents of the named record types; leave it out to export every type. Requires a root API key; a scoped credential is rejected with 403.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.create_export()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scope:** `typing.Optional[ExportRequestScope]` — What to export. `tenant` (the default) exports the data of the API key's environment (live or test): every context in it and its tenant-wide rows, or only the contexts listed in `contextScope`. `subject` exports one person's data, for example to answer an access request: the person named by `subjectType` and `subjectId` or `externalId`.
    
</dd>
</dl>

<dl>
<dd>

**subject_type:** `typing.Optional[str]` — The kind of subject to export: `user` for a person, or an entity-backed namespace such as `org` or `client`, including one you have defined. A namespace with no entities (a plain label) cannot be a subject. Required only when `scope` is `subject`.
    
</dd>
</dl>

<dl>
<dd>

**subject_id:** `typing.Optional[str]` — The platform id of the subject to export. Used only when `scope` is `subject`. Provide exactly one of `subjectId` or `externalId`.
    
</dd>
</dl>

<dl>
<dd>

**external_id:** `typing.Optional[str]` — Your own externalId for the subject, as an alternative to `subjectId` (only when `scope` is `subject`). Provide exactly one of `subjectId` or `externalId`.
    
</dd>
</dl>

<dl>
<dd>

**context_scope:** `typing.Optional[typing.List[str]]` — The contexts to export. Omit it to export every context in the API key's environment and its tenant-wide data (users, namespaces, identity providers). With a list, only those contexts are exported (a context export, or for `scope: subject`, the person's data in those contexts). Each context is reported separately in the manifest; every id must name one of your contexts. An empty list, or a list of more than 100 contexts, is refused with 400.
    
</dd>
</dl>

<dl>
<dd>

**format:** `typing.Optional[ExportRequestFormat]` — Serialization format of the export payload. NDJSON (newline-delimited JSON, one row per line) is the only supported format. The manifest carries a `formatVersion` so you can parse the payload in a forward-compatible way.
    
</dd>
</dl>

<dl>
<dd>

**include_audit_history:** `typing.Optional[bool]` — Whether to also include the audit and version-history trail of the exported data. Exporting version history is not supported: leave it unset or false. A request with `true` is refused with 400. The live rows are always included.
    
</dd>
</dl>

<dl>
<dd>

**reveal_sensitive:** `typing.Optional[bool]` — Whether to export the values of fields your schemas mark sensitive. Defaults to false: sensitive values are written as `[redacted]`, and the manifest lists the fields that were masked. Set true to export them in full; the export records that it revealed them. An export made without it cannot fully restore or migrate a schema with sensitive fields.
    
</dd>
</dl>

<dl>
<dd>

**include_excluded_from_person_export:** `typing.Optional[bool]` — With `scope: subject` only. Schemas can be marked `excludeFromPersonExport` (and an app context `excludeUntypedFromPersonExport`), which leaves their items out of a person's export; the manifest names each one left out with the number of items. Set true to export them anyway, for this export only: the export records that it did. Defaults to false. Setting it true on a tenant export is refused with 400.
    
</dd>
</dl>

<dl>
<dd>

**include_types:** `typing.Optional[typing.List[str]]` — Optional. Export only the records and typed documents of these record types (a type's variants included), at most 50 names. Untyped documents are then left out. With `scope: subject`, folders are left out too, and a reference is listed only when a record or document of a named type holds it; the person's identity row and access profiles are always included. With `scope: tenant` (with or without `contextScope`), everything else in each app context is still exported whole: the app context itself, its schemas, folders, roles, access profiles, scripts, triggers, agents and agent versions, and its identity entities; without `contextScope` the export also still holds the identity namespaces, users, identity providers, connectors and tenant-wide identity entities. The manifest's `completenessVerified` is then false (the check counts whole app contexts). A name no exported app context has is refused with 400; so, for a subject export, is a type excluded from person exports unless `includeExcludedFromPersonExport` is true. Leave it out to export every type; an empty list is refused with 400.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">get_export</a>(...) -> ExportRequestResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reports an export job. Once it has completed, and for 7 days after, the response carries short-lived download URLs (valid for up to 15 minutes) for `manifest.json` and for every volume, and a summary of the manifest; poll again for fresh URLs. `manifest.complete` is false, with `incompleteReasons`, when the export may be missing data; `manifest.completenessVerified` says whether an independent check confirmed it. A failed job carries `failureReason`. Requires a root API key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.get_export(
    id="exp_550e8400e29b41d4a716446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the export job to poll, as returned when the job was submitted.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">cancel_self_erasure</a>(...) -> SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels the signed-in user's own scheduled account deletion in this app while its waiting period runs; nothing is deleted. Once the deletion has started it can no longer be cancelled. Like requesting it, cancelling needs a fresh ID token proving the user just signed in (not the one that requested the deletion), so a deletion the user asked for cannot be cancelled with an API key alone. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.cancel_self_erasure(
    id="er_550e8400e29b41d4a716446655440000",
    id_token="eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The request's id.
    
</dd>
</dl>

<dl>
<dd>

**request:** `SelfErasureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">get_pending_self_erasure</a>() -> SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the signed-in user's account deletion in this app that is still scheduled or running, so the app can show when it will happen and offer to cancel it. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.get_pending_self_erasure()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">request_self_erasure</a>(...) -> SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Schedules the deletion of the signed-in user's own account in this app: their data in this app context and their access to it. Data in your other app contexts is not touched. The user's identity record is deleted too, unless the user still has access or data in another app context of your account, is an owner of the account, or Vectros could not check this. The deletion starts after the app's waiting period (`selfErasureGraceDays`, default 7 days), during which the user can cancel it, and the user is emailed when it is scheduled and when it completes (to the verified email in the ID token). Each record or document it deletes, and the user's identity record when it is deleted, is charged to your Vectros account like any other delete. Requires the user's own scoped token, a fresh ID token proving they just signed in, and account deletion turned on for this app (`allowSelfErasure` on the app context). Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token. The account owner cannot use it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.request_self_erasure(
    id_token="eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `SelfErasureRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">get_self_erasure</a>(...) -> SelfErasureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one of the signed-in user's own account deletions in this app, in any status; once it has completed, with the certificate of what was removed. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.get_self_erasure(
    id="er_550e8400e29b41d4a716446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The request's id.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">download_self_export</a>(...) -> SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns links to the signed-in user's completed data export in this app: the manifest and each archive volume, valid for 5 minutes. Like starting the export, downloading it needs a fresh ID token proving the user just signed in (not the one that started the export), so an export cannot be collected with an API key alone; each download request needs its own. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.download_self_export(
    id="exp_550e8400e29b41d4a716446655440000",
    id_token="eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The export's id.
    
</dd>
</dl>

<dl>
<dd>

**request:** `SelfExportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">get_latest_self_export</a>() -> SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the signed-in user's most recent data export in this app, in any status, so the app can show its progress and offer the download. Carries no download links. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.get_latest_self_export()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">request_self_export</a>(...) -> SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts an export of the signed-in user's own data in this app: the records, documents and folders that deleting their account would remove from this app context, their profile and their access to this app. Data that account deletion would keep because it also belongs to someone else, and data the app leaves out of a person's export, is not included; the export then says that some data was withheld. Sensitive fields are included unless the app masks them (`selfExportMasksSensitive`). When the export is ready, the user is emailed at the verified email in the ID token, unless the app turned the email off (`selfExportReadyEmail: false` on the app context, or `readyEmail: false` in this request where the app context allows it; `readyNotice` `turned_off`); when the token carries no email, none is sent (`readyNotice` `no_address`). Without an email the app polls `GET /v1/me/export`. The user downloads it with `POST /v1/me/export/{id}/download` within 24 hours. One export per user per app every 24 hours. Requires the user's own scoped token, a fresh ID token proving they just signed in, and exporting turned on for this app (`allowSelfExport` on the app context). Optionally, `includeTypes` limits the export to the user's records and documents of the named types; folders and documents without a type are then left out. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token. The account owner cannot use it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.request_self_export(
    id_token="eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiJ1c2VyIn0.c2ln",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `SelfExportRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compliance.<a href="src/vectros/compliance/client.py">get_self_export</a>(...) -> SelfExportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one of the signed-in user's own data exports in this app, in any status. Carries no download links. Refused with 403 (`errorCode` says why) unless the request uses the signed-in user's own scoped token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.compliance.get_self_export(
    id="exp_550e8400e29b41d4a716446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The export's id.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Folders
<details><summary><code>client.folders.<a href="src/vectros/folders/client.py">list_folders</a>(...) -> FolderPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your folders. Pass `parentFolderId` to list the direct children of a specific folder (tree navigation); omit it for a flat list across your account. You can also filter by owner using `userId` or `scope`. Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `folders:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.folders.list_folders(
    parent_folder_id="f47ac10b-58cc-4372-a567-0e02b2c3d479",
    user_id="550e8400-e29b-41d4-a716-446655440000",
    scope="group:eng-team",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**parent_folder_id:** `typing.Optional[str]` — List only the direct children of this folder — the Vectros-assigned UUID of a folder — for tree navigation. Omit for a flat list across your account.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Filter to folders owned by this user — the Vectros-assigned UUID of a user. Use `GET /v1/users?externalId=` to resolve your own external ID to this UUID.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Filter to folders carrying this scope value, in `namespace:value` form (a value is 1-128 chars: a letter or digit first, then letters, digits, `_` or `-`) — for example `group:eng-team`, `org:<id>`, or `client:<id>`. Resolve an entity's UUID from your own identifier via `GET /v1/entities/{namespace}?externalId=`.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of folders to return per page. Must be between 1 and 100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="src/vectros/folders/client.py">create_folder</a>(...) -> FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a folder to organize your documents and records. If `parentFolderId` is omitted, the folder is created under your context's default root folder. Folder creation is idempotent by (slug + parent): if a folder with the same slug already exists under the same parent, that existing folder is returned unchanged instead of a duplicate being created. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing folder was returned) tells the two apart. To overwrite an existing folder's mutable fields instead of returning it unchanged, set `?upsert=true` (this also requires the `folders:u` scope). Requires the `folders:c` scope to create. Being returned the existing folder on a collision is a read of that folder's data and additionally requires the `folders:r` scope — a credential holding `folders:c` alone receives a `400` ("already exists") on collision instead of the folder.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.folders.create_folder()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a folder with the same slug already exists under the same parent its mutable fields (`name`, `description`, and ownership) are overwritten from the request and the version is bumped, instead of the existing folder being returned unchanged; the immutable slug and parent are never changed. A re-applied upsert whose content matches is a no-op (no version bump). Defaults to `false`. Requires the `folders:u` scope in addition to `folders:c`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="src/vectros/folders/client.py">get_folder</a>(...) -> FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single folder by its ID. Requires the `folders:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.folders.get_folder(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="src/vectros/folders/client.py">update_folder</a>(...) -> FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces a folder's name and description. Omitted fields are preserved (a null does not clear a field). The slug and parent folder are immutable and cannot be changed here. Requires the `folders:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.folders.update_folder(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `FolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="src/vectros/folders/client.py">delete_folder</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a folder. The folder must be empty — it must contain no documents, no records, and no sub-folders — and must not be protected. Your context's root folder is protected and cannot be deleted. Requires the `folders:d` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.folders.delete_folder(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="src/vectros/folders/client.py">patch_folder</a>(...) -> FolderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partially updates a folder using an RFC 7386 JSON Merge Patch. The `name`, `description`, and ownership fields (`userId`, `scopes`) are applied when present and left unchanged when omitted; sending any of these as null is rejected, because clearing a field is not supported (omit it instead). Any other field except `expectedVersion` is rejected: `slug` and `parentFolderId`, which are immutable (a folder cannot be re-slugged or moved via the API), and the fields only a response carries, such as `id` and `version`. Pass `expectedVersion` for optimistic concurrency (you get a 409 if the folder changed since you last read it). Requires the `folders:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.folders.patch_folder(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `FolderRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.folders.<a href="src/vectros/folders/client.py">get_folder_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes (create, update, and delete events) for a folder, newest first. Folder version history is always recorded; there is no setting to turn it off. Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `folders:r` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.folders.get_folder_versions(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the folder whose history you want.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` value from the previous page to fetch the next page; omit it for the first page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Inference
<details><summary><code>client.inference.<a href="src/vectros/inference/client.py">list_inference_models</a>() -> ModelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every model that at least one plan includes, whatever your plan: `availableOn` names each model's plan tiers. Each entry also carries the context window and the credit rates per 1K input and output tokens: `regionPricing.base` for global-region requests, `regionPricing.us` for default requests, `longContext` for prompts over its threshold, and `cachePricing` for prompt-cache tokens on a model that has cache prices. A model reached through a `providerAlias` is not listed. Use this to populate model pickers and to validate a request before calling `/v1/chat`, `/v1/rag`, or `/v1/documents/{id}/ask`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inference.list_inference_models()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inference.<a href="src/vectros/inference/client.py">chat_inference</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Streams a model response as Server-Sent Events (SSE). Send the full conversation history in the `messages` array; a message with role `system` is extracted and used as the system prompt. On a pre-paid account, token cost is debited from your inference balance; usage-billed accounts accrue it for post-billing. A request routed through your own `providerAlias` incurs no Vectros token cost. A per-call platform fee is charged to your monthly credit allowance, except when the call fails before any output is streamed: 0.2 credits for a call of up to 30 seconds, then 2 credits per 5 minutes of the call's duration. Requires the `inference:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, ChatMessage

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inference.chat_inference(
    messages=[
        ChatMessage(
            role="system",
            content="content",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**messages:** `typing.List[ChatMessage]` — The conversation history, in order. A message with role `system` is extracted and used as the system prompt; `user` and `assistant` messages are sent to the model as conversation turns. A conversation that ends with an `assistant` message is refused with a 400 for a model that does not accept a prefill (`claude-haiku-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-sonnet-5-6` and `claude-opus-5-5`): end with a `user` message, or name `claude-haiku-4-5`. A conversation that, with `maxTokens`, cannot fit the model's context window is refused with a 400 and `errorCode` `CONTEXT_WINDOW_EXCEEDED` (the check is an estimate). A call routed through `providerAlias` is subject to neither.
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` — Model alias to use, from the list returned by `GET /v1/models`. Defaults to `claude-haiku-5-5`. `claude-haiku-4-5` remains available: name it to use that model. When `providerAlias` is set, this instead names the MODEL on that BYO provider's own id space (opaque to Vectros) — falls back to the provider config's own default model when omitted.
    
</dd>
</dl>

<dl>
<dd>

**max_tokens:** `typing.Optional[int]` — Maximum number of tokens to generate. Defaults to 2048; a value below 1 is refused with a 400, and one above the maximum of 8192 is lowered to it.
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` — Sampling temperature, between 0.0 and 1.0. Higher values produce more varied output. Defaults to 0.7. Ignored for a model that does not accept sampling settings (`claude-haiku-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-sonnet-5-6`, `claude-opus-5-5` and `amazon-ergo-1`), which then samples at its own default.
    
</dd>
</dl>

<dl>
<dd>

**top_p:** `typing.Optional[float]` — Top-p (nucleus) sampling, between 0.0 and 1.0. Ignored when `temperature` is greater than 0, and for a model that does not accept sampling settings.
    
</dd>
</dl>

<dl>
<dd>

**allow_global_region:** `typing.Optional[bool]` — Opt this request into global (non-US) region serving for lower cost. Requires a signed global-processing waiver on your account that permits per-request override; otherwise the request is rejected with 403. When omitted, the request follows your account's default residency setting. Configure data residency under Data Residency and Region settings in the developer portal.
    
</dd>
</dl>

<dl>
<dd>

**provider_alias:** `typing.Optional[str]` — Route this request through a BYO (bring-your-own) model provider config instead of the platform — the alias of a provider config your account has activated (a customer-supplied Anthropic key or OpenAI-compatible endpoint). Requires the corresponding risk waiver on your account and, if the account has accepted the Business Associate Agreement in the developer portal (or Vectros cannot establish whether it has), a current attestation on that provider config; otherwise, or if the alias is unknown or inactive, the request is rejected with 403. The request is sent to the endpoint on that config: `allowGlobalRegion` and your residency settings do not apply, and the provider determines where it is processed. If neither `model` nor the config's default model is set, the request is rejected with 400. When omitted, the request is served by the platform.
    
</dd>
</dl>

<dl>
<dd>

**reasoning:** `typing.Optional[ChatRequestReasoning]` — Whether to receive the model's reasoning. `omit` (the default) sends no reasoning. `stream` sends it as `reasoning_delta` events ahead of the `content_delta` events of the answer, for a model that reasons; a model that does not reason sends none. Reasoning counts against `maxTokens` and is billed as output whether or not you receive it, and `done` is unchanged. Vectros does not log or store the reasoning. The reasoning can quote your documents or messages, so treat it as you treat the answer. Applies to platform-hosted models; a request routed through `providerAlias` ignores it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inference.<a href="src/vectros/inference/client.py">document_ask</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Loads a single document's extracted text, supplies it as context, and streams a model answer about it. The document must have finished processing and have text. If the document exceeds the 32,000-token input cap (estimated as the stored text's bytes divided by 4, about 128,000 bytes), the call returns 413 with no credits charged — use `POST /v1/rag` instead to answer over larger or multi-document collections. Requires the `inference:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inference.document_ask(
    id="id",
    prompt="prompt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**prompt:** `str` — The question or instruction to answer about the document.
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `typing.Optional[str]` — Optional system prompt that overrides the default. Defaults to a generic instruction to act as a helpful document analyst.
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` — Model alias to use, from the list returned by `GET /v1/models`. Defaults to `claude-haiku-5-5`. `claude-haiku-4-5` remains available: name it to use that model. When `providerAlias` is set, this instead names the MODEL on that BYO provider's own id space (opaque to Vectros) — falls back to the provider config's own default model when omitted.
    
</dd>
</dl>

<dl>
<dd>

**max_tokens:** `typing.Optional[int]` — Maximum number of tokens to generate. Defaults to 2048; a value below 1 is refused with a 400, and one above the maximum of 8192 is lowered to it.
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` — Sampling temperature, between 0.0 and 1.0. Defaults to 0.2. Ignored for a model that does not accept sampling settings (`claude-haiku-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-sonnet-5-6`, `claude-opus-5-5` and `amazon-ergo-1`), which then samples at its own default.
    
</dd>
</dl>

<dl>
<dd>

**allow_global_region:** `typing.Optional[bool]` — Opt this request into global (non-US) region serving for lower cost. Requires a signed global-processing waiver on your account that permits per-request override; otherwise the request is rejected with 403. When omitted, the request follows your account's default residency setting.
    
</dd>
</dl>

<dl>
<dd>

**provider_alias:** `typing.Optional[str]` — Route this request through a BYO (bring-your-own) model provider config instead of the platform — the alias of a provider config your account has activated (a customer-supplied Anthropic key or OpenAI-compatible endpoint). Requires the corresponding risk waiver on your account and, if the account has accepted the Business Associate Agreement in the developer portal (or Vectros cannot establish whether it has), a current attestation on that provider config; otherwise, or if the alias is unknown or inactive, the request is rejected with 403. The request is sent to the endpoint on that config: `allowGlobalRegion` and your residency settings do not apply, and the provider determines where it is processed. If neither `model` nor the config's default model is set, the request is rejected with 400. When omitted, the request is served by the platform.
    
</dd>
</dl>

<dl>
<dd>

**reasoning:** `typing.Optional[DocumentAskRequestReasoning]` — Whether to receive the model's reasoning. `omit` (the default) sends no reasoning. `stream` sends it as `reasoning_delta` events ahead of the `content_delta` events of the answer, for a model that reasons; a model that does not reason sends none. Reasoning counts against `maxTokens` and is billed as output whether or not you receive it, and `done` is unchanged. Vectros does not log or store the reasoning. The reasoning can quote your documents or messages, so treat it as you treat the answer. Applies to platform-hosted models; a request routed through `providerAlias` ignores it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inference.<a href="src/vectros/inference/client.py">rag_inference</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs hybrid search over your indexed content, then streams a model answer grounded in the top results. The SSE stream emits a `search_results` event first (carrying the matched results and their metadata), an optional `truncation_warning` if some retrieved results were dropped before the prompt was built — either because they didn't fit the model's context window or because a result had no groundable text to include — then `content_delta` chunks, and finally a terminal `done` event. Requires the `inference:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inference.rag_inference(
    query="query",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — The natural-language question to answer over your indexed content. The request body is limited to 8 KB (8,192 bytes); a larger body is refused with a 413. This field is a question, not a place for bulk context; large context belongs in your indexed content, retrieved via search.
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `typing.Optional[str]` — Optional system prompt that overrides the default. Defaults to a generic instruction to answer using only the provided context. The request body is limited to 8 KB (8,192 bytes); a larger body is refused with a 413.
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[str]` — Model alias to use, from the list returned by `GET /v1/models`. Defaults to `claude-haiku-5-5`. `claude-haiku-4-5` remains available: name it to use that model. When `providerAlias` is set, this instead names the MODEL on that BYO provider's own id space (opaque to Vectros) — falls back to the provider config's own default model when omitted.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[RagSearch]` 
    
</dd>
</dl>

<dl>
<dd>

**max_tokens:** `typing.Optional[int]` — Maximum number of tokens to generate. Defaults to 1024; a value below 1 is refused with a 400, and one above the maximum of 4096 is lowered to it.
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` — Sampling temperature, between 0.0 and 1.0. Defaults to 0.3, favoring more deterministic, retrieval-grounded answers. Ignored for a model that does not accept sampling settings (`claude-haiku-5-5`, `claude-sonnet-5`, `claude-sonnet-5-5`, `claude-sonnet-5-6`, `claude-opus-5-5` and `amazon-ergo-1`), which then samples at its own default.
    
</dd>
</dl>

<dl>
<dd>

**allow_global_region:** `typing.Optional[bool]` — Opt this request into global (non-US) region serving for lower cost. Requires a signed global-processing waiver on your account that permits per-request override; otherwise the request is rejected with 403. When omitted, the request follows your account's default residency setting.
    
</dd>
</dl>

<dl>
<dd>

**provider_alias:** `typing.Optional[str]` — Route this request through a BYO (bring-your-own) model provider config instead of the platform — the alias of a provider config your account has activated (a customer-supplied Anthropic key or OpenAI-compatible endpoint). Requires the corresponding risk waiver on your account and, if the account has accepted the Business Associate Agreement in the developer portal (or Vectros cannot establish whether it has), a current attestation on that provider config; otherwise, or if the alias is unknown or inactive, the request is rejected with 403. The request is sent to the endpoint on that config: `allowGlobalRegion` and your residency settings do not apply, and the provider determines where it is processed. If neither `model` nor the config's default model is set, the request is rejected with 400. When omitted, the request is served by the platform.
    
</dd>
</dl>

<dl>
<dd>

**reasoning:** `typing.Optional[RagRequestReasoning]` — Whether to receive the model's reasoning. `omit` (the default) sends no reasoning. `stream` sends it as `reasoning_delta` events ahead of the `content_delta` events of the answer, for a model that reasons; a model that does not reason sends none. Reasoning counts against `maxTokens` and is billed as output whether or not you receive it, and `done` is unchanged. Vectros does not log or store the reasoning. The reasoning can quote your documents or messages, so treat it as you treat the answer. Applies to platform-hosted models; a request routed through `providerAlias` ignores it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Records
<details><summary><code>client.records.<a href="src/vectros/records/client.py">batch_get_records</a>(...) -> BatchGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches multiple records by ID in one call (`ids`, maximum 100). The response contains only the records you can access — any id that does not exist, belongs to another account/AppContext, or is outside your token's scope is silently omitted, with no per-id existence signal, matching the not-found behavior of the single-record GET. Payloads are hydrated the same way a by-id GET hydrates them (payloads externalized to object storage are rehydrated for this response). Requires the `records:r` scope (and, for a scoped token, `records:r:<type>` per record type).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.batch_get_records(
    ids=[
        "550e8400-e29b-41d4-a716-446655440000"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.List[str]` — The record ids to fetch (required; maximum 100; an empty list returns none). Any id you cannot access — nonexistent or outside your account or token scope — is silently omitted from the response, so a missing id never reveals whether that record exists.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">batch_lookup_records</a>(...) -> BatchLookupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reserved endpoint for batch lookup and reference resolution. With the `records:r` scope it answers 501 (not implemented). The published response shape correlates results to each input and carries a per-item status envelope. Requires the `records:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.batch_lookup_records()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**requests:** `typing.Optional[typing.List[BatchLookupInput]]` — The lookups to resolve (the `requests` array). Each carries a `ref` you supply, echoed back on its result group so you can correlate results to inputs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">batch_write_records</a>(...) -> BatchWriteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Writes up to 50 records per request in `best_effort` mode and up to 50 with `atomicity: all_or_nothing`, in a single request. Each item in `items` has exactly the same shape, and goes through exactly the same validation, authorization and idempotency rules, as the body of a single `POST /v1/records` — including schema validation, `externalId` idempotency, unique-field enforcement, and the `records:c:<type>` scope check, which is applied per item against that item's own record type. A batch is not a way to write a type your credential could not write one at a time.

`atomicity` selects how the batch commits. `best_effort` (the default) writes each item independently: some can succeed while others fail, and each item's own outcome is reported. When the request runs out of time, the items it did not start report `not_attempted`: nothing was written or charged for them, so send them again. `all_or_nothing` commits every item in one transaction — if any item fails, no record is created or updated at all, and every item that was itself fine reports `not_committed` while the ones that failed report why. Because the transaction is bounded by the number of stored entries rather than by the number of records, a large `all_or_nothing` batch can be refused as too large to commit atomically even when it is within the item limit; the error says so, and nothing is written when it happens. Each `externalId` and each value of a `unique` lookup field counts as one more entry per record: up to 48 records that each carry an `externalId` fit in one `all_or_nothing` batch, and about 32 when each also carries one `unique` value.

Within one `all_or_nothing` batch a unique value cannot move from one record to another: an item that takes an `externalId` or `unique` value another item in the same batch releases is refused with the whole batch. Send the two writes in separate requests.

The response is HTTP 200 whenever the batch was processed at all — including when every item failed — so always inspect `results` rather than relying on the status code. Match each result to the item you sent using its `index`. Give every item an `externalId`: after a `504`, or when no answer arrives, some or all of the items may have been written. Send the same batch again: an item whose `externalId` was already written is not created a second time (it reports `conflict` when your credential cannot read the record), and an item without one is created again, unless a unique field refuses it. Requires the `records:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, RecordRequest

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.batch_write_records(
    items=[
        RecordRequest()
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**items:** `typing.List[RecordRequest]` — The records to write (required; an empty list writes nothing). Each item has the same shape as the body of a single create-record request (`POST /v1/records`), and goes through the same schema validation, `externalId` idempotency, unique-field enforcement and scope check — the `records:c:<type>` check being applied per item, against that item's own record type.
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — Applies to every item, exactly as it does on a single `POST /v1/records`: when `true`, an item whose `externalId` already exists overwrites that record instead of returning it unchanged. Requires the `records:u:<type>` scope in addition to `records:c:<type>`, checked per item. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**allow_clear:** `typing.Optional[bool]` — Only relevant with `?upsert=true`; same meaning as on a single `POST /v1/records`. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**atomicity:** `typing.Optional[BatchWriteRequestAtomicity]` — Controls how the batch commits. `best_effort` (the default, maximum 50 items) commits each item independently and reports a per-item outcome, so some items can succeed while others fail or, when the request runs out of time, are `not_attempted`. `all_or_nothing` (maximum 50 items) commits every item in one transaction: if any item fails, no record is created or updated at all and the items that were themselves fine come back with status `not_committed`. Because that transaction is bounded by the number of stored entries rather than by the number of records, a large `all_or_nothing` batch can still be refused as too big to commit atomically even when it is within the item limit — nothing is written when that happens (each `externalId` and each `unique` lookup value is one more entry: up to 48 records that each carry an `externalId` fit, about 32 when each also carries one `unique` value). Any value other than these two is rejected rather than treated as the default, so a typo can never silently downgrade a transactional batch.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">list_records</a>(...) -> RecordPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of records in your account as a `{data, nextCursor}` page. Supply exactly one of `type`, `folderId`, or `recent=true` to choose the mode: `type` lists all records of a single type; `folderId` lists all records in a folder (any type); and `recent=true` returns the account-wide recently-updated feed across all types, newest first. You may combine `type` with `folderId` to list a single type within a folder. The owner filters (`userId`, `scope`) further narrow the type and folder modes; the `recent` feed is standalone and ignores all filters. Each token only sees the record types it is scoped to read. Requires the `records:r` scope. By default the response returns the indexed projection of each record; set `includePayload=true` to include full payloads. A page can hold fewer than `limit` records (or none) while `nextCursor` is set: page until it is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.list_records(
    type="intake_form",
    folder_id="f47ac10b-58cc-4372-a567-0e02b2c3d479",
    user_id="550e8400-e29b-41d4-a716-446655440000",
    scope="group:eng-team",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `typing.Optional[str]` — The record type to list, e.g. `intake_form`: only records of that type are returned. Required unless `folderId` or `recent=true` is given.
    
</dd>
</dl>

<dl>
<dd>

**folder_id:** `typing.Optional[str]` — List all records in this folder, regardless of type. The value is a Vectros-assigned folder UUID. Required unless `type` or `recent=true` is given; may be combined with `type` to list a single type within the folder.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Filter to records owned by this user. The value is the Vectros-assigned UUID of a user; resolve one from your own ID via `GET /v1/users?externalId=`.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Filter to records carrying this scope value, in `namespace:value` form (a value is 1-128 chars: a letter or digit first, then letters, digits, `_` or `-`) — for example `group:eng-team`, `org:<id>`, or `client:<id>`. Resolve an entity's UUID from your own identifier via `GET /v1/entities/{namespace}?externalId=`. Combine with `type` or `folderId`.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to return per page. Allowed range 1–100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**include_payload:** `typing.Optional[bool]` — Set to `true` to include each record's full payload in this response, rehydrating any externally stored payloads (hydration is capped per page). Defaults to `false`, which returns only the indexed projection; fetch a full payload via `GET /v1/records/{id}`.
    
</dd>
</dl>

<dl>
<dd>

**recent:** `typing.Optional[bool]` — Set to `true` to return the account-wide recently-updated feed across all record types, newest first — a type-agnostic activity view. This mode is standalone: it ignores `type`, `folderId`, and the owner filters. Per-record scope still applies — you see only the record types your token may read.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">create_record</a>(...) -> RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new record of a given type. The `payload` is validated against that type's schema before the record is stored. Identify the type by sending `typeName`, `schemaId`, or both (they must agree); if you send only `schemaId`, the type is taken from that schema. Optionally supply an `externalId` to make the create idempotent — if a record of the same type with the same `externalId` already exists in your context, that existing record is returned unchanged instead of a duplicate being created. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing record was returned) tells the two apart. To overwrite an existing record's content instead of returning it unchanged, set `?upsert=true` (this also requires the `records:u:<type>` scope). Requires the `records:c:<type>` scope to create. Being returned the existing record on a collision is a read of that record's data and additionally requires the `records:r:<type>` scope — a credential holding `records:c:<type>` alone receives a `400` ("already exists") on collision instead of the record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.create_record(
    type_name="intake_form",
    schema_id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    payload={
        "first_name": "Jane",
        "email": "jane@example.com"
    },
    folder_id="f47ac10b-58cc-4372-a567-0e02b2c3d479",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `RecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a record with the same `externalId` already exists its content is overwritten (the submitted `payload` and mutable fields are applied and the version is bumped) instead of being returned unchanged; the immutable `externalId` and `schemaId`/`typeName` are never changed. `userId` and `scopes`, when you send them, are applied under the same rules as `PUT /v1/records/{id}`. A re-applied upsert whose content matches is a no-op (no version bump, no charge), with one exception: when you send a value for a sensitive field without the `records:s:<type>` scope, it is always an ordinary update (charged, one more version, triggers run, a stale `expectedVersion` gives a 409). To avoid that, send the field back as `[redacted]`, which keeps the stored value, or change single fields with `PATCH`. Defaults to `false`. Requires the `records:u:<type>` scope in addition to `records:c:<type>`.
    
</dd>
</dl>

<dl>
<dd>

**allow_clear:** `typing.Optional[bool]` — Only relevant with `?upsert=true`, which overwrites an existing record as a full replacement. If the submitted `payload` omits (or sends as null) a stored field that a list or lookup response returns only as an indexed projection (a large record whose payload is stored externally), the overwrite is rejected unless you set `allowClear=true` to confirm that clearing those fields is intended. Use PATCH to update without clearing omitted fields. The same applies to a field that a republish of public copies added to the record's list results, until the next `PUT` or `PATCH` of the record. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">get_record</a>(...) -> RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single record by its Vectros-assigned ID, including its full payload (payloads that were externalized to object storage are rehydrated for this response). Sensitive fields are masked according to the record's schema. Requires the `records:r:<type>` scope. A record outside your account or scope returns 404 (not found) rather than revealing its existence. By default the read is eventually consistent: a write that completed moments ago may not be visible yet. Pass `consistent=true` for a strongly consistent read that always reflects every write completed before the request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.get_record(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the record to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**consistent:** `typing.Optional[bool]` — When `true`, the record is read with strong consistency: the response reflects every write to this record that completed before this request started. Use it when a decision depends on the record's latest state. It is metered as one ordinary read, but it is slower than the default, so use it only where you need it. `false` (the default) is the ordinary read; any other value is rejected with 400, as is the parameter on the other data endpoints. It does not replace `expectedVersion` on an update: a write that lands between this read and your update is still caught only by the version check.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">update_record</a>(...) -> RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces a record's payload and mutable fields. This is a full replacement: the `payload` you send overwrites the existing payload entirely, so include every field you want to keep (use the PATCH endpoint to change only specific fields). `typeName` and `schemaId` are immutable and cannot be changed. The new payload is validated against the record's schema. Pass `expectedVersion` to make the update conditional on the record not having changed since you last read it (optimistic concurrency). Requires the `records:u:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.update_record(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the record to update.
    
</dd>
</dl>

<dl>
<dd>

**request:** `RecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**allow_clear:** `typing.Optional[bool]` — A `PUT` is a full replacement: if the submitted `payload` omits (or sends as null) a stored field that a list or lookup response returns only as an indexed projection (a large record whose payload is stored externally), the update is rejected unless you set `allowClear=true` to confirm that clearing those fields is intended. Use PATCH to update without clearing omitted fields. The same applies to a field that a republish of public copies added to the record's list results, until the next `PUT` or `PATCH` of the record. Defaults to `false`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">delete_record</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a record. This is a hard delete: the record is removed and a tombstone is recorded (you can later retrieve it via `GET /v1/records/{id}/tombstone`), plus an audit-trail entry when the record's type keeps version history (`capabilities.auditHistory`, on by default). While that history is kept, `POST /v1/records/{id}/restore` can bring the record back as a new record, without the values of its sensitive fields. Requires the `records:d:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.delete_record(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the record to delete.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">patch_record</a>(...) -> RecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Partially updates a record using an RFC 7386 JSON Merge Patch. The `payload` object is deep-merged into the existing payload: keys you send overwrite (recursing into nested objects), a key set to null is deleted, and keys you omit are left unchanged — so you can change a single field without re-sending the rest (unlike the full-replacement PUT). Top-level fields (`status`, `folderId`, `userId`, `scopes`) are set when present and left unchanged when omitted; sending a top-level field as null is rejected (clearing a top-level field is not supported — omit it instead). Any other field except `expectedVersion` is rejected: `typeName`, `schemaId`, `externalId`, and `indexMode`, which are immutable; `expiresAt`, which you change with `PUT /v1/records/{id}`; and the fields only a response carries, such as `id` and `version`. The merged result is validated against the schema. Pass `expectedVersion` to make the patch conditional (optimistic concurrency, 409 on conflict). Requires the `records:u:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.patch_record(
    id="550e8400-e29b-41d4-a716-446655440000",
    payload={
        "status": "done"
    },
    expected_version=5,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the record to patch.
    
</dd>
</dl>

<dl>
<dd>

**request:** `RecordRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">delete_record_if</a>(...) -> RecordDeleteIfResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a record only if every condition in `where` holds for the values it holds at the moment it is deleted: use it to discard a draft nobody has submitted, or to clean up a claim that has not been renewed, when another request may be changing the record at the same time. If a condition does not hold, nothing is deleted and the request is refused with `DELETE_IF_CONDITION_NOT_MET`; do not repeat it unchanged, read the record. A change to a field you do not test does not refuse it. Apart from the conditions it deletes as `DELETE /v1/records/{id}` does, with the same version-history entry and delete triggers, except that a record another request deletes first, while this one runs, is `404`. A string, number, boolean, date, instant, enum or reference field can be tested unless it is sensitive (otherwise `400` `DELETE_IF_FIELD_NOT_ELIGIBLE`). When the record's payload is stored externally (see `payloadExternalized` on the record), only fields declared `inline: true` can be tested; any other is `400` `DELETE_IF_PAYLOAD_EXTERNALIZED`. Send an `Idempotency-Key` to make a retry safe. Requires both the `records:d:<type>` and the `records:r:<type>` scope, because the answer tells you something about the values you test, with ownership checked as for deleting and reading the record. Charged as a record delete.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.delete_record_if(
    id="id",
    idempotency_key="discard-draft-8412",
    where={
        "status": {"eq": "draft"}
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**where:** `typing.Dict[str, typing.Any]` — Conditions on the values the record holds when it is deleted, by field id (1 to 10 fields). Every one must hold. Each is an object of operators: `eq`; `in` (a list of up to 25 values); `lt`, `lte`, `gt`, `gte` (number, date and instant fields); or `exists` on its own (`true`: the field has a value; `false`: it has none). A comparison with a field that has no value is false; add `orAbsent: true` beside it to accept that case too.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A request repeated under the same key within 24 hours, by the same credential, receives the first attempt's response, when that attempt succeeded or ended `DELETE_IF_OUTCOME_UNKNOWN`; a refused attempt is not remembered, so a retry is decided again. The body is compared byte for byte; the same key with a different request is `422`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">aggregate_records</a>(...) -> RecordAggregateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Counts the records of a type, optionally narrowed by a lookup match (the same fields and rules as `POST /v1/records/lookup`) or by owner (`userId`, `scope`, as on `GET /v1/records`), and can compute `sum`, `min`, `max` and `avg` of a field and a count grouped by a field in the same call. Only records you can read are counted, exactly the records paging the equivalent lookup or list would return.

One call examines at most 10,000 records, 20 MB of data or 10 seconds, whichever comes first. When it stops before the end, `complete` is false, `count` is a lower bound, and `nextCursor` continues the aggregate: pass it back as `startFrom` with the rest of the request unchanged, and combine the results (counts and sums add, take the smallest `min` and the largest `max`, recompute `avg` from `sum` and `valueCount`; group counts add exactly while every call's `groups.complete` is true). The result is exact or a stated lower bound, never an estimate. It is not a snapshot: a record written while an aggregate is being continued can be counted twice or not at all, since each call counts the records as it reads them.

A field you aggregate or group by must be kept inline by the type's schema (a lookup field, a `sortBy` target, or a field marked `filterable` or `inline`), and must not be sensitive. Each call is billed as one read for each started 1,000 records it examines or each started 1 MB of data it processes, whichever is larger, and at least one. With an `owner` filter, the records examined include the owner's records of other types. Requires the `records:r:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.aggregate_records(
    type="invoice",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — The record type to aggregate over (for example, `invoice`).
    
</dd>
</dl>

<dl>
<dd>

**match:** `typing.Optional[RecordAggregateMatch]` 
    
</dd>
</dl>

<dl>
<dd>

**owner:** `typing.Optional[RecordAggregateOwner]` 
    
</dd>
</dl>

<dl>
<dd>

**metrics:** `typing.Optional[typing.List[RecordAggregateMetric]]` — The aggregates to compute. The count of matching records is always returned; list `sum`, `min`, `max` or `avg` metrics here to compute them too.
    
</dd>
</dl>

<dl>
<dd>

**group_by:** `typing.Optional[str]` — A field to group the count by. The response then carries the count for each value of the field, up to 100 values, largest first.
    
</dd>
</dl>

<dl>
<dd>

**max_examined:** `typing.Optional[int]` — The most records this call examines before it stops and returns a cursor to continue from. 1 to 10,000; defaults to 10,000. Not applied to a token whose read is limited to some records, which always examines up to 10,000.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Continuation cursor: pass the `nextCursor` returned by the previous call, with every other field unchanged, to continue an incomplete aggregate. Omit it to start from the beginning.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">lookup_records</a>(...) -> RecordLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finds records by the value of a lookup field declared on the type's schema. Provide exactly one lookup mode: `value` (exact match), `from`+`to` (inclusive range) or `prefix` (string fields only); range and prefix lookups need a field declared with `rangeEnabled`. Range and prefix results are ordered by the field's value, exact-match results by the lookup's sort key (on a `rangeEnabled` field, by record key instead), ascending unless `order=desc`. Range and prefix lookups are not supported on a sensitive field, because its value is stored as a blind index and has no sortable order. An exact-`value` lookup on a sensitive field is also rejected on this GET endpoint — the value must not appear in the URL — so use the `POST /v1/records/lookup` body variant for sensitive fields.

A `value` lookup can additionally be narrowed to a window of the lookup field's **sort key** using `sortFrom` and/or `sortTo` (inclusive) — for example, one session's records created since a timestamp. The sort key is whatever the schema declares as that lookup's `sortBy` (`createdAt` by default, `lastUpdated`, or another field), and bounds are given in that field's own units — epoch milliseconds for the two timestamp options. **Records that have no value for the sorted field are never included in a bounded window** — they are ordered ahead of every record that does have one, and a `sortFrom`/`sortTo` window only ever selects from records carrying a value. The sorted field does not have to be `required`.

Narrowing is available on any equality lookup your schema declares, including one beyond the fast-lookup budget, and on `externalId` — which is always ordered by creation time, so its bounds are epoch milliseconds whatever the schema says. It is rejected (`400`) for a field declared with `rangeEnabled`, for a lookup whose `sortBy` names a sensitive field (a sensitive value is stored as a blind index and has no order), and for a window whose start is after its end. Ownership fields are not lookup fields on this endpoint at all — see the `field` parameter.

While paging a narrowed lookup, keep every other parameter identical. The cursor is valid only for the exact query that returned it — changing `order`, `sortFrom`, `sortTo`, or dropping them altogether, is rejected rather than silently resumed at a position that means something different in the new query.

Results are paginated: set `limit` for the page size and pass the returned `nextCursor` back as `startFrom` for the next page. **Keep paging until `nextCursor` is null** — a page can come back empty or shorter than `limit` while more results remain, so an empty page is not the end of the results. Requires the `records:r:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.lookup_records(
    type="intake_form",
    field="email",
    value="jane@example.com",
    values=[
        "open"
    ],
    prefix="jane",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — The record type to look up, e.g. `intake_form`.
    
</dd>
</dl>

<dl>
<dd>

**field:** `str` — The name of the lookup field to match on, as declared on the type's schema.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Exact value to match. Mutually exclusive with `from`/`to`, `prefix` and `values`. Rejected for a sensitive field — use `POST /v1/records/lookup` instead so the value is not exposed in the URL.
    
</dd>
</dl>

<dl>
<dd>

**values:** `typing.Optional[typing.Union[str, typing.Sequence[str]]]` 

Exact values to match, for a lookup declared over several fields — one value per field, in the order the lookup declares them, given as a repeated parameter (`?field=status,area&values=open&values=billing`). Mutually exclusive with `value`; a single `values` is identical to `value`.

You may supply fewer values than the lookup declares, as long as they are a leading run of its fields; doing so returns the records grouped by the fields you left unspecified. Narrowing with `sortFrom`/`sortTo` then requires a value for every field, because the ordering is only continuous within one fully specified combination.
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Inclusive lower bound of a range lookup (requires `to`; range-enabled, non-sensitive fields only). Mutually exclusive with `value` and `prefix`.
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — Inclusive upper bound of a range lookup (requires `from`).
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` — Prefix to match (range-enabled, non-sensitive string fields only). Mutually exclusive with `value` and `from`/`to`.
    
</dd>
</dl>

<dl>
<dd>

**sort_from:** `typing.Optional[str]` — Inclusive lower bound on the lookup field's sort key, narrowing a `value` match to records at or after this point. Use with `value`; combine with `sortTo` to bound both ends. Give the bound in the same form as the sorted field's own values — epoch milliseconds when the lookup sorts by `createdAt` or `lastUpdated`. Records with no value for the sorted field are never included in a bounded window.
    
</dd>
</dl>

<dl>
<dd>

**sort_to:** `typing.Optional[str]` — Inclusive upper bound on the lookup field's sort key, narrowing a `value` match to records at or before this point. Use with `value`; combine with `sortFrom`.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to return per page. Allowed range 1–100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**include_payload:** `typing.Optional[bool]` — Set to `true` to include each record's full payload, rehydrating any payloads stored externally (capped per page). Defaults to `false`, which returns only the indexed projection.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[LookupRecordsRequestOrder]` — Sort direction: by the field's value for a range or prefix lookup, by the lookup's sort key for an exact-match lookup (by record key on a `rangeEnabled` field). `asc` (the default) or `desc`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">lookup_records_by_body</a>(...) -> RecordLookupPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Body-based equivalent of `GET /v1/records/lookup`. Use this when looking up by a sensitive field: the value travels in the request body (and is blind-indexed server-side) instead of in the URL query string, so it never lands in access, CDN, or proxy logs. The GET variant rejects an exact-value lookup on a sensitive field and directs you here. Non-sensitive exact-value, range (`from`+`to`), and prefix lookups also work here, as does narrowing a `value` lookup by the field's sort key with `sortFrom`/`sortTo` — see the GET variant for what the sort key is and when narrowing by it is available. Returns the same `{data, nextCursor}` envelope and uses the same pagination as the GET variant; keep paging until `nextCursor` is null rather than stopping on an empty page. Requires the `records:r:<type>` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.lookup_records_by_body(
    type="intake_form",
    field="ssn",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — The record type to look up (for example, `intake_form`).
    
</dd>
</dl>

<dl>
<dd>

**field:** `str` — Name of the lookup field declared on the schema. For a field marked sensitive, this body variant is required (the GET variant rejects looking up by a sensitive value). For a lookup declared over several fields, give those field names joined with commas (`status,area`) and put the values in `values`.
    
</dd>
</dl>

<dl>
<dd>

**value:** `typing.Optional[str]` — Exact value to match, case included. Mutually exclusive with `from`/`to`, `prefix` and `values`. Sensitive fields can only be looked up by exact value, and only through this body variant. For a lookup over several fields, use `values` instead.
    
</dd>
</dl>

<dl>
<dd>

**values:** `typing.Optional[typing.List[str]]` 

Exact values to match, for a lookup declared over several fields — one value per field, in the order the lookup declares them. Mutually exclusive with `value`; a single-element list is exactly `value` written uniformly.

You may supply fewer values than the lookup declares, as long as they are a leading run of its fields: on a lookup over `[status, area, owner]` you can match `status`, or `status` and `area`, but never `area` alone. Supplying fewer values returns the records grouped by the fields you left unspecified; `sortFrom`/`sortTo` then need every value, because sorting is only continuous within one fully specified combination.
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Inclusive lower bound for a range lookup (requires `to`; range-enabled, non-sensitive fields only). Mutually exclusive with `value` and `prefix`.
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — Inclusive upper bound for a range lookup (requires `from`).
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` — Prefix to match (range-enabled, non-sensitive string fields only). Mutually exclusive with `value` and `from`/`to`.
    
</dd>
</dl>

<dl>
<dd>

**sort_from:** `typing.Optional[str]` — Inclusive lower bound on the lookup field's sort key, narrowing a `value` match to records whose sort key is at or after this point. Use with `value`; may be combined with `sortTo` to bound both ends. Give the bound in the same form as the sorted field's own values — epoch milliseconds when the lookup sorts by `createdAt` or `lastUpdated`. Records with no value for the sorted field are never included in a bounded window.
    
</dd>
</dl>

<dl>
<dd>

**sort_to:** `typing.Optional[str]` — Inclusive upper bound on the lookup field's sort key, narrowing a `value` match to records whose sort key is at or before this point. Use with `value`; may be combined with `sortFrom`.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor — pass the `nextCursor` returned by the previous page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of records to return per page (1–100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[RecordLookupRequestOrder]` — Sort direction for the returned results: `asc` (default) or `desc`.
    
</dd>
</dl>

<dl>
<dd>

**include_payload:** `typing.Optional[bool]` — When true, externalized record payloads are returned in full in this response (capped per page). Defaults to false, which returns only the indexed projection.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">geocode_record</a>(...) -> GeocodeQueuedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Looks up the address of one `geo` field filled from an address (`geocode.from`) again, even though the address has not changed. The field becomes PENDING and its coordinates are removed at once, on the record and on any public copy; they are filled again only if the new lookup finds the address (status OK). Follow it with `geocodeStatus` on a read of the record. Charged 1 credit when the new result is saved on the record, like any address lookup, and counted toward the tenant's daily geocoding limit. If the record has a public view, the re-check also updates its public copy up to twice (when the old location is cleared and when the new result is saved); each of those updates is charged at the normal write rate, in addition to the 1 credit. Note that each request after the field settles starts a new, charged lookup. It is refused for a field whose coordinates you supplied, a field with no address, and a field already `PENDING`. Requires the `records:u:<type>` scope, with ownership checked as for updating the record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.geocode_record(
    id="id",
    field="location",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**field:** `str` — The id of a `geo` field of the record's schema that is filled from an address (`geocode.from`).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">get_record_public_view</a>(...) -> PublicViewCopyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a record whose type has a `publicView` in `projection` mode: what the public sees of it, which is the fields the type lists, as last copied from the record. `published` is false when the record is not public now. Requires the `records:r:<type>` scope, with ownership checked as for reading the record.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.get_record_public_view(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">get_record_tombstone</a>(...) -> TombstoneResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the tombstone left behind when a record was hard-deleted, confirming the deletion and recording when it happened. Look it up using the deleted record's original ID. Requires the `records:r:<type>` scope, granted without a `data_scope` restriction: the owner of a deleted record cannot be checked, so a credential confined to an ownership compartment (e.g. `data_scope: {scope:org: [org_A]}`) cannot read tombstones, including for records it owned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.get_record_tombstone(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">get_record_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of past versions for a record, as a paginated `{data, nextCursor}` page. This is available only when the record type's schema has audit history enabled (the default); if it is disabled, the endpoint returns 409. Requires the `records:r:<type>` scope. History follows the item: a caller who can read the item now reads all of its history, including entries recorded while it had a different owner, different scopes or, for a document, a different type. One exception: a credential that may update the item and has no reveal scope is not shown entries that changed only sensitive values. A page can hold fewer entries than usual, or none, while `nextCursor` is set. Keep paging until `nextCursor` is null.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.get_record_versions(
    id="550e8400-e29b-41d4-a716-446655440000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The Vectros-assigned UUID of the record whose version history you want.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` from the previous page; omit it for the first page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">increment_record</a>(...) -> RecordIncrementResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Keep a counter on its own lean record type: `indexMode` `NONE`, small, the counted field `inline: true`, no `rangeEnabled`/`allowOverflow` lookups. On a searchable type an increment does not re-index the record, because the counted field cannot be searchable or filterable, except once, on the first increment after the type's schema changes. Lookups that copy the record are each updated too; whoever keeps a counter there accepts that cost. Adds `by` to one `number` field of a record as a single database operation, so concurrent requests never overwrite each other's change: each one is applied to the value as it is at that moment, with no version to match. Under heavy contention a request can still be answered `409` without an error code; retry it. Send an `Idempotency-Key` to make a retry safe: retry a `5xx` or a lost response with the same key and it is not added again (short of a fault in the platform's own key store right after the increment). The result must stay within plus or minus 9007199254740991. Optional limits in `where` are checked against the NEW value in the same operation; if one does not hold, nothing changes and the request is refused with `INCREMENT_CONDITION_NOT_MET`. The field's own schema `validation.min`/`max` always apply too. A field with no value counts as 0. The record's `version` and update time change as for any update, and it records a version-history entry and fires the type's update triggers. On a type whose `indexMode` is not `NONE` it re-indexes the record for search (and may embed it again) only on the first increment after the type's schema changes; keep a busy counter on a type with `indexMode` `NONE`. Allowed only for a `number` field that is not sensitive, searchable or filterable, not a lookup field or a lookup's `sortBy`, not an address source of a `geo` field and not copied into a public view (otherwise `400` `INCREMENT_FIELD_NOT_ELIGIBLE`). A lookup that keeps a copy of the record (`rangeEnabled`, `allowOverflow`) is updated in the same operation. When the record's payload is stored externally (under storageProfile STANDARD, at 4096 bytes or more: see `payloadExternalized` on the record), only a field declared `inline: true` can be incremented; any other is `400` `INCREMENT_PAYLOAD_EXTERNALIZED`. Requires the `records:u:<type>` scope, with ownership checked as for updating the record. Charged as a record update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.increment_record(
    id="id",
    idempotency_key="booking-8412",
    field="booked",
    by=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**field:** `str` — The id of a `number` field of the record's schema. It must not be sensitive, searchable or filterable, a lookup field, a lookup's `sortBy`, an address source of a `geo` field, or part of a public view.
    
</dd>
</dl>

<dl>
<dd>

**by:** `int` — The whole number to add; negative to subtract. Not 0. A field with no value counts as 0.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A request repeated under the same key within 24 hours, by the same credential, receives the first attempt's response without adding again, when that attempt succeeded or ended `INCREMENT_OUTCOME_UNKNOWN`; a refused attempt is not remembered, so a retry is decided again. The body is compared byte for byte; the same key with a different request is `422`.
    
</dd>
</dl>

<dl>
<dd>

**where:** `typing.Optional[RecordIncrementLimits]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">restore_record_version</a>(...) -> RecordRestoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Puts a record back to an earlier state from its version history: the state it had immediately before the change recorded by the version-history entry you name (`versionId`, from `GET /v1/records/{id}/versions`). The restore is an ordinary update of the record's `payload`: it is validated against the schema, checks unique fields, runs triggers and webhooks, writes a normal version-history entry (an update whose change reason names the entry restored from) and is charged as one update. A restore never changes a record's ownership, scopes, folder, type or `externalId`. Sensitive fields are kept redacted in version history, so they cannot be restored: each keeps its current value and is listed in `notRestored`.

A record that has been deleted can be restored too, while its version history is kept: omit `versionId` to restore it as it was when it was deleted. It comes back as a NEW record, with a new `id`, created in the same app context through the normal create path (charged as one create), with the owner, scopes and `externalId` its version history records, not the folder it was in (an entry written before 0.34.0 records an organization and a client in place of scopes: they come back as its `org:` and `client:` scopes); an item that had no owner records none, and that is set as for any create. Creating it for that owner must be allowed to you, as for any create. Restoring it again from the same version returns the record already restored when it has an `externalId` (`200`; from another version, `409 RESTORED_FROM_ANOTHER_VERSION`); without one, each restore creates another copy, so send an `Idempotency-Key` to make a retry safe (short of a fault on our side right after the restore: a retry can then create a second copy). References to the old `id` are not updated. Restoring a deleted record requires the `records:c:<type>` scope as well, and access to all of that type's data (a grant limited to some of it is not enough).

Data that was erased (a right-to-erasure request, or a deleted app context or account) cannot be restored. Requires the `records:r:<type>` and `records:u:<type>` scopes. The record type's schema must have audit history enabled (the default). Restore follows the item too: any entry of the item's history can be restored by a caller who may write the item now; restoring a deleted item needs what its creation would.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.restore_record_version(
    id="550e8400-e29b-41d4-a716-446655440000",
    idempotency_key="restore-8412",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the record to restore (for a deleted record, its old id).
    
</dd>
</dl>

<dl>
<dd>

**request:** `VersionRestoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A restore repeated under the same key within 24 hours, by the same credential, receives the first attempt's response and writes nothing again, when that attempt succeeded or ended `RESTORED_ANSWER_INCOMPLETE` (also when it restored only part, listing the rest in `notRestored`: to try those again, use a new key); a refused attempt is not remembered. The body is compared byte for byte; the same key with a different request is `422`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.records.<a href="src/vectros/records/client.py">set_record_if</a>(...) -> RecordSetIfResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets one or more fields of a record only if every condition in `where` holds, as a single database operation. The conditions are checked against the values the record holds at that moment. When the change itself makes a condition false, only one of several racing requests succeeds: use it to claim a job, move a record from one status to the next, or take a lease. Unlike an update with `expectedVersion`, a change to an unrelated field does not refuse it. If a condition does not hold, nothing changes and the request is refused with `SET_IF_CONDITION_NOT_MET`; do not repeat it unchanged, read the record. New values are validated as an update validates them. The record's `version` and update time change as for any update, and it records a version-history entry and fires the type's update triggers. A field can be set when it is a string, number, boolean, date, instant or enum that is not sensitive, not listed in the `fields` of the type's public view, not that view's `publishWhen` field, not an address source of a `geo` field and not the field that names the person of a membership; a searchable or filterable field only on a record whose `indexMode` is `NONE`; a lookup field, or a lookup's `sortBy`, unless the lookup is `unique`, `rangeEnabled` or beyond the type's fast-lookup budget (an `allowOverflow` or composite lookup) (otherwise `400` `SET_IF_FIELD_NOT_ELIGIBLE`). Any of those types, and a reference (`eq`, `in` and `exists`), can be tested in `where` unless it is sensitive. When the record's payload is stored externally (see `payloadExternalized` on the record), only fields declared `inline: true` can be set or tested; any other is `400` `SET_IF_PAYLOAD_EXTERNALIZED`. Send an `Idempotency-Key` to make a retry safe. Requires both the `records:u:<type>` and the `records:r:<type>` scope, because the answer tells you something about the values you test, with ownership checked as for updating and reading the record. Charged as a record update.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.records.set_record_if(
    id="id",
    idempotency_key="claim-8412",
    set_={
        "status": "claimed",
        "claimedBy": "worker-7"
    },
    where={
        "status": {"eq": "ready"},
        "leaseUntil": {"lt": {}, "orAbsent": True}
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**set:** `typing.Dict[str, typing.Any]` — The new value of each field, by field id: 1 to 20 of the schema's string, number, boolean, date, instant or enum fields. Fields you do not name keep their value. A field cannot be cleared this way.
    
</dd>
</dl>

<dl>
<dd>

**where:** `typing.Dict[str, typing.Any]` — Conditions on the values the record holds BEFORE the change, by field id (1 to 10 fields). Every one must hold. Each is an object of operators: `eq`; `in` (a list of up to 25 values); `lt`, `lte`, `gt`, `gte` (number, date and instant fields); or `exists` on its own (`true`: the field has a value; `false`: it has none). A comparison with a field that has no value is false; add `orAbsent: true` beside it to accept that case too.
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A request repeated under the same key within 24 hours, by the same credential, receives the first attempt's response, when that attempt succeeded or ended `SET_IF_OUTCOME_UNKNOWN`; a refused attempt is not remembered, so a retry is decided again. The body is compared byte for byte; the same key with a different request is `422`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Schemas
<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">list_schemas</a>(...) -> SchemaPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of the record schemas defined in your account. Filter by `userId` or `scope` to scope to an owner, by `surface` to list the types bindable to one surface, or by `recordType` to resolve the single schema for a type directly. Filtering by `surface=user` lists your account-wide identity schemas regardless of the calling context (a `user`-surfaced schema always has one tenant-wide home). Filtering by `surface=entity` returns your own app context's entity schemas first, then the tenant-wide home's, through a single cursor — an entity schema may live in either home depending on where its namespace is placed (see `POST /v1/namespaces`). Every other listing covers the calling context only. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.list_schemas(
    user_id="550e8400-e29b-41d4-a716-446655440000",
    scope="org:6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    surface="document",
    record_type="intake_form",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Filter to schemas owned by this user — the Vectros-assigned UUID of a user in your account. Use `GET /v1/users?externalId=` to resolve a UUID from your own external id.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Filter to schemas carrying this scope value, as a single `namespace:value` entry — for example `org:6ba7b810-9dad-11d1-80b4-00c04fd430c8` or `group:eng-team`. `org` and `client` are reserved namespace names; others are namespaces you registered yourself. Resolve a namespace's UUID from your own identifier with `GET /v1/entities/{namespace}?externalId=`.
    
</dd>
</dl>

<dl>
<dd>

**surface:** `typing.Optional[str]` — Filter to schemas bindable to this surface: `record`, `document`, `user`, or `entity` — identity entities in any namespace (`org`, `client`, or one you registered) bind under the single `entity` surface. Returns only schemas whose allowed surfaces include the given one — useful for listing, say, document types separately from record types. `user` is fully account-wide: filtering by it lists your account's identity schemas regardless of the calling context, since a `user`-surfaced schema always has one tenant-wide home. `entity` is NOT account-wide in the same sense. An entity schema is homed in the app context of the credential that created it. A schema created with a root API key is tenant-wide and visible from every context. So filtering by `entity` reads your own context's entity schemas together with the tenant-wide ones — a different caller context can see a different result. `record` and `document` list within the calling context only.
    
</dd>
</dl>

<dl>
<dd>

**record_type:** `typing.Optional[str]` — Resolve the single schema for this record type — the natural handle for a schema, and the direct alternative to remembering its opaque id. Returns a one-element page, or an empty page if no such schema exists. Resolved in the calling context for record and document types; combine with `surface=user` to resolve an account-wide identity schema, or `surface=entity` to resolve one from your own context plus the tenant-wide home (see the `surface` parameter). A type name may have several schemas in one context — a shared base, plus per-owner variants declared via `basedOn` — and resolution shadows by ownership: your own `userId`- or `scope`-owned variant wins if you have one, otherwise the shared base. For a scoped credential the owner is always your own token identity; `userId`/`scope` here only apply as an explicit owner selector for a root API key (a scoped credential's own identity always governs resolution, and a `scope` filter still narrows the result afterward regardless of credential type).
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged, and do not parse it or construct one. Keep every other query parameter identical while paging. A cursor is checked against the part of the query that decides where the listing reads, so reusing it with, for example, a different folder or owner is refused with a 400; not every change to the other parameters is detected, though, and a cursor reused after one returns pages that match neither query.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of schemas to return per page (1–100; defaults to 20).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">create_schema</a>(...) -> SchemaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Defines a new record type with optional field definitions, validation rules, and lookup indexes. Idempotent by `typeName` within the same ownership scope: re-creating an existing `typeName` returns the existing schema rather than failing. The response's `created` field (and the HTTP status — 201 when created, 200 when an existing schema was returned) tells the two apart. To reconcile an existing schema to the submitted shape instead of returning it unchanged, set `?upsert=true` (this also requires the `schemas:u` scope; only legal schema changes are applied — migration-locked changes are rejected). Requires the `schemas:c` scope to create. Being returned the existing schema on a collision is a read of that schema's data and additionally requires the `schemas:r` scope — a credential holding `schemas:c` alone receives a `400` ("already in use") on collision instead of the schema. A `basedOn` variant that applies to a scope (one that declares `scopes`, or that takes a scope from your credential when you leave `scopes` out) governs every caller in that scope who has no variant of their own, so creating one requires `schemas:u` as well as `schemas:c`; a variant owned only by a `userId` requires only `schemas:c`. A variant of a public record type also requires the public-publish capability, because it publishes its records.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, FieldDef, LookupDef

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.create_schema(
    type_name="intake_form",
    display_name="Client Intake Form",
    description="Captures initial client information",
    fields=[
        FieldDef(
            field_id="first_name",
            field_type="string",
            required=True,
            searchable=True,
        ),
        FieldDef(
            field_id="email",
            field_type="string",
            required=True,
        )
    ],
    lookup_fields=[
        LookupDef(
            field_name="email",
            unique=True,
        )
    ],
    capabilities={
        "auditHistory": True
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `SchemaRequest` 
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a schema with the same `typeName` already exists it is reconciled to the submitted shape under the same rules as `PUT /v1/schemas/{id}` (what you omit is kept, and a supplied `fields`, `lookupFields`, `renderHints` or `capabilities` replaces the stored one whole) instead of being returned unchanged; `typeName` and migration-locked lookup attributes (`rangeEnabled`/`sortBy`/`sensitive`) cannot be changed and a request to do so is rejected. A re-applied upsert whose declared shape is unchanged is a no-op (no schema-version bump). Defaults to `false`. Requires the `schemas:u` scope.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">get_schema</a>(...) -> SchemaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single record schema by its id. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.get_schema(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">update_schema</a>(...) -> SchemaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a record schema. Fields you omit are preserved; `typeName` is immutable and cannot be changed. Collection fields (`fields`, `lookupFields`, `renderHints`, `capabilities`) are replaced in full when supplied. Because `capabilities` is replaced in full, omitting `triggersEnabled` clears it — the request is refused with 409 if that would disable triggers while trigger rules still fire off this schema, so delete those rules first. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.update_schema(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema to update.
    
</dd>
</dl>

<dl>
<dd>

**request:** `SchemaRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">delete_schema</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a record schema. The request is refused with 409 if records of this type still exist — delete those records first, since every record must reference a live schema. A customization (`basedOn` with an owner) is refused only while records bound to it exist; in a type with more than 10,000 records the check cannot finish, and it then counts as in use. The same applies to documents bound to this schema (for a schema declaring the `document` surface) — delete those documents first. A lineage base (a schema other schemas declare `basedOn`) also cannot be deleted while any such variant still exists — delete the variant schema(s) first. It is likewise refused while any trigger rule fires off this schema — delete those trigger rules first — and, for a schema declaring the `user` or `entity` surface, while any user or entity bound to it still exists. Requires the `schemas:d` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.delete_schema(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema to delete.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">get_backfill</a>(...) -> SchemaBackfill</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The latest backfill or dry run of this schema, and its progress. `status` is absent when none has run. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.get_backfill(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">backfill</a>(...) -> SchemaBackfill</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies a schema's lookup and search settings to records that already exist, in the background. Changing a schema does not do this on its own: until you run a backfill, a new lookup or searchable field reaches an older record only when that record is next written, and a new search mode reaches an existing record only when that record is next written. Use `dryRun` first to see how many records would change and what it would cost. A backfill and a dry run are charged for the records they check, and each record a backfill changes is charged once (see Pricing), within your monthly credit limit. A backfill starts about 90 seconds after the request, when the schema's latest change is in use everywhere; a dry run starts at once. A backfill covers records only; typed documents are not changed. If a run with the same options is already in progress, that one is returned. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.backfill(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema.
    
</dd>
</dl>

<dl>
<dd>

**dry_run:** `typing.Optional[bool]` — `true` to count the records a backfill would change and price it, without changing anything. It runs in the background like a backfill, and costs one setup operation and the price of the records it checks. The price leaves out the charge for text over 2 KB. Default `false`.
    
</dd>
</dl>

<dl>
<dd>

**kinds:** `typing.Optional[typing.List[SchemaBackfillRequestKindsItem]]` — Which work to do: `lookups` writes the entries of the lookups the records lack; `index` brings the records into line with the type's search mode and searchable fields. Default: every kind the schema owes. A kind you name runs even when the schema does not owe it: every record is checked again, and only one that does not match is changed.
    
</dd>
</dl>

<dl>
<dd>

**webhooks:** `typing.Optional[bool]` — `true` to send a `record.indexed` webhook for each record the backfill indexes, to the subscriptions that receive that event. Each delivery attempt is charged at the usual webhook price. Default `false`: a backfill sends no webhooks, and fires no triggers.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">stop_backfill</a>(...) -> SchemaBackfill</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stops the backfill or dry run in progress. Records already changed stay changed and stay charged; the rest are left as they were. Records already checked stay charged. Run a new backfill to continue: it checks every record again, and records already done are not changed again. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.stop_backfill(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">get_schema_republish</a>(...) -> PublicViewRepublishResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The progress of the latest republish of a `projection` schema's public copies. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.get_schema_republish(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">republish_schema_public_view</a>(...) -> PublicViewRepublishResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For a schema whose `publicView` is in `projection` mode: rewrites every record's public copy from the record as it is now, in the background. A republish also starts on its own whenever the public view changes or a variant (`basedOn`) gains or loses one of the view's `fields`, so you need this only to repair copies. Each copy written is billed as a record write. A republish may also write a published record itself, once, when its payload is in secondary storage (`payloadExternalized` is true) and it was last written before the view listed one of its `fields`. A list or lookup then returns the view's `fields` for that record. That write raises the record's `version` by one and is not billed. A record that is not published is usually left as it is. If a published record's public fields are too large for its public copy (at most 256 KB), or do not fit in the record's primary storage beside its other inline fields (lookup, filterable and `inline: true` fields), the record is not public until you save it with fields that fit. The republish counts it in `oversize`. If one is already running for the current public view and making progress, that one is returned. Requires the `schemas:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.republish_schema_public_view(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.schemas.<a href="src/vectros/schemas/client.py">get_schema_versions</a>(...) -> ModelDataVersionPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the audit trail of changes to a record schema, newest first (create, update, and delete). Schema version history is always recorded — there is no per-schema toggle to disable it. Requires the `schemas:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.schemas.get_schema_versions(
    id="6ba7b810-9dad-11d1-80b4-00c04fd430c8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The id of the schema whose version history you want.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor — pass the `nextCursor` value from the previous page to fetch the next one.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scripts
<details><summary><code>client.scripts.<a href="src/vectros/scripts/client.py">execute_script</a>(...) -> ScriptExecuteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs a script you previously pushed to `POST /v1/scripts`, under your own credential, and returns what it returned. Every write the script makes is buffered and committed as ONE transaction after the script finishes: either all of them land or none do, and the response is sent only after they have committed — so everything in `result` is committed state or the script's own computation over it. On any failure the body is the standard error envelope and, except for `EXECUTION_OUTCOME_UNKNOWN`, nothing the script staged is committed. A document's text is stored before the commit, so a `200` also means that the text of every document the script wrote is stored. If a text cannot be stored, the execution fails with a `500` (`errorCode` `INTERNAL_ERROR`) and nothing is committed; you can send it again, also with the same `Idempotency-Key`. Because the writes are one transaction, an entity's `externalId` cannot be freed (by a delete or by changing it) and given to another entity in the same run; the run fails with a `400` saying so. Free it in one run and reuse it in the next.

**Permission.** Requires the `scripts:x` scope — the permission to *execute* — separate from the `scripts:c` permission to push scripts. Bare `scripts:x` grants every script in the context; `scripts:x:<name>` grants exactly that script name, every version of it. Execution discloses no source, so `scripts:r` is not needed. Inside the script, every read and write is enforced by your credential's data scopes exactly as the equivalent REST call would be — `scripts:x` alone can read and write nothing.

**Input.** Your script sees `input.event` (the literal `"execute"`), `input.userId` (your credential's user id, or null), and `input.params` (the `input` object you sent, verbatim). That is the same `input` grammar a trigger rule uses, so one script can serve both by branching on `input.event`. When the script version declares an `inputSchema`, your `input` is checked against it before anything runs (a `400` naming every problem, the same words a script tool's call gets) and an optional member sent as null is removed; a version without one gets `params` unvalidated, and a script that needs a shape checks for it and throws. The script's `declaredInputContract` is documentation for readers and is not enforced.

**Budget.** Seconds of useful work: the script has up to 25 s of wall clock and a bounded number of statements and host calls; a runaway script is stopped early with `RESOURCE_LIMIT_EXCEEDED`. The transaction is bounded by the number of stored entries it writes — 100 entries after merging — rather than by the number of entities: creating a folder costs 4 entries; creating a plain text document or a record costs 1 entry plus one per range-indexed lookup field and per lookup past the first 7 (`allowOverflow`), plus one for an `externalId` and one per value of a `unique` lookup field. So "create a folder and file N documents" holds about 92 plain documents, 46 with one range field, 30 with two, and 46 plain documents that each carry an `externalId`; deleting a record or document costs 3 entries (2 if it keeps no history) plus the same extras, a folder 6; each `records.check` counts as 1 entry; if a script exceeds the limit the error says so (`WRITE_BUFFER_CAP_EXCEEDED`, with `total` and `limit`) and nothing is committed. This request takes the write-path limits (burst, credit ceiling, principal quota) once, before the script runs — there is no free-read allowance here, so an account over its credit ceiling is refused even for a read-only script. Reads the script performs are metered as reads, writes as writes, and execution time beyond what those operations include is charged as script execution time (see `GET /v1/usage`).

**Reads inside the script.** A `get` sees the script's own staged writes. A list, query or lookup never shows a row the script has deleted, shows a row it re-saved with the updated content, and does not show a row it created — you hold that row's id from `create()`. A `get`, list, query or lookup can trail a write another request just committed by a moment, unless it is a `records.get(id, { consistent: true })`; an `update` reads the item it changes with a consistent read (or this execution's own pending write to it).

**Retries.** Send an optional `Idempotency-Key` header (1–128 characters of letters, digits, `.`, `_`, `:` or `-`) to make a retry safe: a request repeated under the same key within 24 hours receives the same response as the first attempt without executing again — when that first attempt SUCCEEDED (a duplicate still in flight is refused with `409 IDEMPOTENCY_IN_PROGRESS`; the same key on a different request is refused with `422 IDEMPOTENCY_KEY_REUSED`). A first attempt that FAILED with any other status is not remembered: the same key is free to try again, so a retry after a `400` or a `429` executes. In the rare case the platform cannot record the response (a fault on our side right after the execution), a retry executes again. If an execution's outcome cannot be determined — the script did not finish inside the budget, or a fault occurred during or after the commit, while its writes may have committed — the response is `500 EXECUTION_OUTCOME_UNKNOWN` carrying `execution.id`, and a keyed retry receives that same answer: inspect what the script would have written, then use a NEW key for a new attempt. When a key is present the serialised `result` is capped at 16 KB instead of 256 KB. Without a key, a lost response cannot be distinguished from a failed one; re-read before retrying.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, ScriptRefRequest

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.scripts.execute_script(
    idempotency_key="order-8412-attempt",
    script_ref=ScriptRefRequest(
        name="notify-assignee",
        version="3",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**script_ref:** `ScriptRefRequest` 
    
</dd>
</dl>

<dl>
<dd>

**idempotency_key:** `typing.Optional[str]` — Optional. 1–128 characters of letters, digits, `.`, `_`, `:` or `-`. A request repeated under the same key within 24 hours, by the same credential, receives the first attempt's response without executing again — when that attempt succeeded or ended `EXECUTION_OUTCOME_UNKNOWN`; a failed attempt is not remembered. The body is compared byte for byte, so the same key with a differently formatted body is a different request (`422`). With a key present the serialised `result` is capped at 16 KB.
    
</dd>
</dl>

<dl>
<dd>

**input:** `typing.Optional[typing.Dict[str, typing.Any]]` — A JSON object your script receives as `input.params`. When the script version declares an `inputSchema`, this object is checked against it before the script runs (a `400` naming every problem; an optional member sent as null is removed); otherwise the platform does not validate or interpret it — a script that needs a shape checks for it and throws, which reaches you as a `400` carrying the script's own message. The script's `declaredInputContract` describes this object for readers; it is not enforced. Sized by the request body limit (256 KB for this endpoint). Omitting it is the same as `{}`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/vectros/scripts/client.py">list_scripts</a>(...) -> ScriptPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your scripts. Pass `name` to list every version of one script name (oldest first); omit it for a flat list across every name in your account (newest first). Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `scripts:r` scope. **Each row's `source` is omitted by default** (`sourceOmitted: true`) — scripts are immutable per version, so a name's version history can otherwise carry every version's complete source in one response. Pass `?includeSource=true` to get it back inline, or fetch one version's full source with a by-id GET. To get only the newest version of a name, use `GET /v1/scripts/latest`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.scripts.list_scripts(
    name="notify-assignee",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` — List every version of this script name (oldest first), instead of a flat cross-name list.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of scripts to return per page. Must be between 1 and 100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**include_source:** `typing.Optional[bool]` — Include each row's full `source` inline instead of the default omitted projection. Costs the same per-row weight a by-id GET pays; at `limit=100` on large scripts this can approach the response-payload ceiling. Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/vectros/scripts/client.py">create_script</a>(...) -> ScriptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stores a new version of a script object. Every POST creates a genuinely new version — this is NOT idempotent-by-name: pushing `name` again always creates a new row with `scriptVersion` auto-incremented (the first version pushed for a name is 1). `source` is stored as-is: nothing parses or validates it at push time. A version runs when a trigger rule references it (`POST /v1/triggers`) or when `POST /v1/scripts/execute` names it. `provisionedBy` MAY BE SET ON ABSENT, NEVER CHANGED, evaluated against the CURRENT LATEST version of this `name` at push time: if the latest version has no marker recorded, this push may set any value; if the latest version already has one, an omitted value inherits it forward and a DIFFERENT value is refused — a live comparison against whichever version is newest at push time, not a value fixed for the name's whole history. Pushing onto an EXISTING name with no `provisionedBy` recorded on its current latest version additionally requires that you were the caller who pushed that latest version: the same user for a key or token bound to a user, otherwise the same API key (a token bound to no user counts as the key it was minted with). Your account's root key may push onto any name. A latest version that recorded no caller may be pushed onto by any caller holding `scripts:c`. A name carrying a `provisionedBy` marker is exempt from this check (proving you can supply or inherit the matching marker is itself the ownership proof there). Requires the `scripts:c` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.scripts.create_script(
    name="notify-assignee",
    source="({ ok: true });",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ScriptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/vectros/scripts/client.py">get_script</a>(...) -> ScriptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single script version by its ID. Requires the `scripts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.scripts.get_script(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/vectros/scripts/client.py">update_script</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Scripts are immutable per version; this endpoint always returns a 400 regardless of scope or credential — push a new version via `POST /v1/scripts` instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.scripts.update_script(
    id="id",
    name="notify-assignee",
    source="({ ok: true });",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `ScriptRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/vectros/scripts/client.py">delete_script</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes one script version by ID. Deleting one version does not affect any other version of the same name. Requires the `scripts:d` scope. Refused with 409 if a live trigger rule still references this version — either directly (a pinned `scriptRef`), or via `"latest"` when this IS the newest version of its name. Delete or re-point those rules first. Refused with 409 too while a migration is running this version: stop it first. Also refused with a retryable 409, deleting nothing, when it cannot be told yet whether this is the newest version (for example just after several of this name's newest versions were deleted, or while its first version is gone and the listing has not caught up) and a `"latest"` rule depends on the script: try again shortly.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.scripts.delete_script(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scripts.<a href="src/vectros/scripts/client.py">get_latest_script</a>(...) -> ScriptResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the newest version of the script named `name`. `source` is omitted by default (`sourceOmitted: true`), as in the list; pass `?includeSource=true` to include it. Requires the `scripts:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.scripts.get_latest_script(
    name="notify-assignee",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — The name of the script.
    
</dd>
</dl>

<dl>
<dd>

**include_source:** `typing.Optional[bool]` — Include the full `source` instead of omitting it. Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Search
<details><summary><code>client.search.<a href="src/vectros/search/client.py">content</a>(...) -> SearchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs a hybrid, semantic, or text search across the content you have indexed. By default it returns both documents and records in a single unified result set; pass `contentTypes` to narrow the results (for example `["documents"]`). Each result carries a `sourceType` discriminator (`Document` or `GenericRecord`) so you can branch on the type. Requires the `search:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.search.content()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `typing.Optional[str]` — The search query, expressed in natural language or as keywords. Required, unless `filters` holds at least one filter or `sortBy` names a field. With no query: a `$near` filter returns the matches within the radius, nearest first; a `sortBy` field returns the matches of the filters in that field's order; any other filter returns its matches in a fixed order, the same on every page. A filter has to narrow the results to count: an empty value (`""` or a blank string) narrows nothing, and an empty list, or a filter on `context_id` or `tenant_id`, is refused. If no filter counts, the request fails with `400`. A search with no query is billed as a `TEXT` search whatever `mode` says. When more than 2,000 index entries match, the response carries `incompleteResults: true`.
    
</dd>
</dl>

<dl>
<dd>

**mode:** `typing.Optional[SearchRequestMode]` — How results are ranked. HYBRID combines semantic and keyword ranking (recommended). SEMANTIC ranks by vector similarity only. TEXT ranks by keyword matching only. Defaults to HYBRID.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum number of results to return. Must be between 1 and 100. Defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — The number of results to skip, for pagination. Must be between 0 and 200. Defaults to 0.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[str]` — Restrict results to content owned by this user — the Vectros-assigned UUID of a user in your account. Use `GET /v1/users?externalId=` to look up a user's ID from your own identifier.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[str]` — Restrict results to content carrying this scope value, in `namespace:value` form (a value is 1-128 chars: a letter or digit first, then letters, digits, `_` or `-`) — for example `group:eng-team`, `org:<id>`, or `client:<id>`. Scope values are attached to records and documents at creation (the `scopes` field). Use `GET /v1/entities/{namespace}?externalId=` to look up an entity's ID from your own identifier. Mutually exclusive with `scopeFilters` — use this for a single value, `scopeFilters` for more than one (several namespaces, or several values of one).
    
</dd>
</dl>

<dl>
<dd>

**scope_filters:** `typing.Optional[typing.List[str]]` — Restrict results to content matching ALL of these scope values — for example `["org:<id>", "client:<id>"]` to narrow to one specific client within one specific org. Each entry uses the same `namespace:value` form as `scope`. One namespace may be named more than once, meaning any of its values: `["org:a", "org:b", "org:c"]` searches content in any of those three orgs. A value named twice, or a second namespace named more than once, is rejected. A `filters.scope` beside a repeated namespace is rejected too. At most 50 entries. With a scoped credential, every value must be one it can read. A semantic or hybrid search sends only the named values of a namespace to the search index when that costs fewer conditions, so a credential with access to many scope values can stay within the index's 100 conditions by naming the ones to search. Mutually exclusive with `scope` — use `scope` for a single value.
    
</dd>
</dl>

<dl>
<dd>

**filters:** `typing.Optional[typing.Dict[str, FilterValue]]` — Field-level filters applied to your document and record metadata. Each key is a field name, and top-level keys are AND-combined. Each value is one of: a scalar (string, number, or boolean) for an exact match; an array of scalars to match any one of them; or an operator map for ranges, negation, and membership. The supported operators are a closed set: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte` (each takes a scalar) and `$in`, `$nin` (each takes an array of scalars). Operators within one map are AND-combined, so `{"price":{"$gte":100,"$lte":500}}` expresses a closed range; `$in` and `$nin` may not be combined with other operators. Numbers and booleans are matched by type, so the field must have been ingested under a typed schema; dates may be sent as ISO 8601 strings or epoch milliseconds. Unknown operators, non-scalar operands, and malformed field names are rejected with a 400, and so is a string bound of `$gt`, `$gte`, `$lt` or `$lte` that is empty, is the word `TO` in any case, or holds anything but letters, digits and `_ . : + - / @ , # & % =`. A field of type `geo` takes the `$near` operator: `{"location":{"$near":{"lat":47.6062,"lon":-122.3321,"radiusMeters":5000}}}` keeps only content whose location is within `radiusMeters` (1 to 2,000,000) of the point, measured as great-circle distance on a sphere, inclusive. `$near` must be the only operator in its map, and at most one `$near` is allowed per request. Each result then carries `distanceMeters`. With a query and no `sortBy`, results keep their relevance order. Without `typeName`, a `$near` on a field that is not of type `geo` matches nothing: the result is empty, not an error. With `typeName`, a `$near` on a field that no schema of that type declares as `geo` is a `400`. This check does not apply to a key that reaches every app context: that key gets an empty result. In place of `lat` and `lon`, `$near` may name an `address` (a string of up to 200 characters): it is looked up to a point, the search runs from that point, and the response carries it as `resolvedNear`. An address needs a `typeName`, and the field must be a `geo` field of that type, for every key; otherwise the search is a `400`, and nothing is looked up. A lookup of an address this app context has not looked up recently costs 1 credit, whether or not a location is found. Searching near an address is not included on the Free plan, and needs the current version of the Geocoding waiver; until a tenant has signed it, the search is a `400` `GEOCODING_WAIVER_V2_REQUIRED`. A semantic or hybrid search can send at most 100 filter conditions to the search index (each value of a list or `$in` is one, and a range is up to two, or up to four when it can match a number, date or instant array); past that it is a `400` `SEARCH_FILTER_TOO_LARGE`. A filter on `context_id` or `tenant_id` is a `400`: a search covers what the credential can read.
    
</dd>
</dl>

<dl>
<dd>

**text_mode:** `typing.Optional[SearchRequestTextMode]` — How query terms are matched by the keyword engine when the mode is TEXT or HYBRID. OR matches content containing any query term (broadest recall). AND requires every term to be present (higher precision). In OR and AND, common English words are left out of the query by default (see `stopwords`). PHRASE requires the terms to appear as a contiguous sequence. COMPLEX accepts boolean operators (AND, OR, NOT), grouping with parentheses and quoted phrases; field-scoped clauses, range syntax, the escape character, `<` or `>` before a word outside quotes, a `/` outside quotes other than inside a word such as `and/or`, a single quote other than an apostrophe inside a word or around a phrase without parentheses or double quotes, unbalanced parentheses or quotes, parentheses nested more than 10 levels deep, NOT directly before another NOT, a space between `+` or `-` and `*`, and a query that cannot be read (for example one that ends in AND) are rejected with a 400. When omitted, defaults to PHRASE (with a slop of 3) in HYBRID mode and OR in TEXT mode. A keyword query holds at most 64 different words, and outside PHRASE at most 64 different joined words, such as node.js or a quoted phrase. A PHRASE or COMPLEX query holds at most 256 words, repeats included, and so do the different joined words of any other query together. Above a limit, a TEXT search is a `400` `SEARCH_TOO_MANY_WORDS`, and so is a HYBRID search that sets AND, PHRASE or COMPLEX. A HYBRID search in OR, or without a `textMode`, accepts a longer query: the semantic part uses all of it and the keyword part its beginning, up to these limits.
    
</dd>
</dl>

<dl>
<dd>

**min_similarity:** `typing.Optional[float]` — The minimum semantic similarity score a result must have to be included, on a scale of 0.0 to 1.0. Results scoring below this threshold are dropped. Applies when the mode is SEMANTIC or HYBRID. Defaults to 0.15 when omitted.
    
</dd>
</dl>

<dl>
<dd>

**min_text_relevance:** `typing.Optional[float]` — A relative relevance floor for the keyword leg, given as a fraction from 0 to 1 of the TOP result's score — results scoring below (top score × this value) are dropped. Keyword scores are unbounded and depend on the query, so this is a relative cutoff rather than an absolute score: for example, 0.5 keeps only results at least half as relevant as the best hit. Applies when the mode is HYBRID. Defaults to 0.3 when omitted; send 0 to keep all keyword matches.
    
</dd>
</dl>

<dl>
<dd>

**slop:** `typing.Optional[int]` — The phrase-match slop: the number of intervening positions allowed between query terms when `textMode` is PHRASE (0 means the terms must be exactly adjacent). Ignored for the other text modes.
    
</dd>
</dl>

<dl>
<dd>

**stopwords:** `typing.Optional[SearchRequestStopwords]` — Whether common English words (stopwords such as `and`, `the`, `of` and `to`) are dropped from the keyword query when `textMode` is OR or AND. `en`, the default, drops them, so a word like `and` neither widens an OR match nor is required by an AND match; a query made only of stopwords is searched as sent. `none` keeps every word. PHRASE and COMPLEX always keep every word, and the semantic leg always searches the whole query.
    
</dd>
</dl>

<dl>
<dd>

**stemming:** `typing.Optional[bool]` — Whether the keyword query also matches other forms of each word, through an English stemmed, accent-folded copy of the text (`invoice` finds `invoices`, `cafe` finds `café`); an exact match scores higher. `false` matches the words as written. Default: `true` in TEXT mode, `false` in HYBRID mode. Applies to OR, AND and PHRASE; COMPLEX is always exact.
    
</dd>
</dl>

<dl>
<dd>

**unique_documents:** `typing.Optional[bool]` — When true, returns at most one chunk per source item, so a single document or record cannot appear more than once in the results. Defaults to true.
    
</dd>
</dl>

<dl>
<dd>

**content_types:** `typing.Optional[typing.List[SearchRequestContentTypesItem]]` — Narrow results to specific content types. When omitted, empty, or set to both values, the search returns all content (documents and records) in a single unified result set, which is the default behavior. Each returned result carries a `sourceType` discriminator so you can tell documents and records apart. Pass `["documents"]` for documents only, or `["records"]` for records only.
    
</dd>
</dl>

<dl>
<dd>

**folder_id:** `typing.Optional[str]` — Restrict results to content (documents or records) in this EXACT folder. Folders hold a mix of documents and records. Provide the Vectros-assigned UUID of a folder; use `GET /v1/folders` to list your folders. To match a folder AND all of its descendants, use `rootFolderId` instead.
    
</dd>
</dl>

<dl>
<dd>

**root_folder_id:** `typing.Optional[str]` — Restrict results to content (documents or records) anywhere under this folder subtree — the folder itself and all of its descendants. Provide the Vectros-assigned UUID of a top-level (root) folder. Applies to documents and records alike. Use `folderId` instead to match a single exact folder.
    
</dd>
</dl>

<dl>
<dd>

**type_name:** `typing.Optional[str]` — Restrict results to content of a specific schema type — for example `patient`, `intake_form`, or `runbook`. Applies to both documents and records: any item whose bound schema type matches is kept. On its own it narrows both documents and records to that type; combine it with `contentTypes` to narrow within a single content type — for example `contentTypes: ["documents"]` with `typeName: "runbook"` searches only runbook documents. Untyped content (ingested without a schema) never matches a `typeName` filter.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[str]` — Restrict results to content created at or after this ISO-8601 UTC timestamp. Useful for incremental queries (for example, finding anything ingested in the last hour), for isolating just-created content from older history, and for time-bounded analytics. Pair it with `createdBefore` to define a window.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[str]` — Restrict results to content created at or before this ISO-8601 UTC timestamp. Pair it with `createdAfter` to define a window, or use it alone to find content older than a cutoff (for example, in archival or cleanup workflows).
    
</dd>
</dl>

<dl>
<dd>

**require_complete:** `typing.Optional[bool]` — A fail-closed override. When true, the request returns HTTP 503 instead of partial results if one of the search engines is unavailable. Defaults to false, in which case an outage degrades to the surviving engine and the response carries `degraded: true` along with the failed engines in `degradedLegs`. Set this to true only when complete results are required and a degraded answer is unacceptable. If you have more memberships than one request reads, the call is refused with a `400` `MEMBERSHIPS_LIMITED` instead; trying again does not help. Any other answer that would carry `incompleteResults: true` is refused with a `503`.
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[str]` — The result order. Omit it for relevance order. `distance` orders results nearest first; it requires a `$near` filter, and either no `query` or `mode` TEXT (it is rejected with a 400 for HYBRID and SEMANTIC). Any other value is the id of a field to order by: a `number` or `date` field that a schema of `typeName` declares `filterable` and not `sensitive`. It requires `typeName`, and a field no schema of that type declares so is a 400 (not checked when no schema of that type exists in the caller's app context, or for a key that reaches every app context: a field that is not sortable then orders nothing, and ties decide the order). With a `query`, a field order needs `mode` TEXT (a 400 for HYBRID and SEMANTIC); with no `query` it runs as a keyword-index search whatever `mode` says. Items without a value in that field come last, in either direction; ties are ordered by distance when a `$near` filter is present, then by relevance. A record is ordered by a field only once it has been indexed with that field filterable. A `TEXT` search with a `$near` (ordered by distance or not) returns no keyword-highlighted snippet: `snippet` falls back to an excerpt of the item. A search with no `query` runs as a keyword-index search whatever `mode` says, so content indexed for semantic search only is not found by it, nor by a `TEXT` search ordered by distance or by a field. A search ordered by distance or by a field returns at most one result per item (`uniqueDocuments` does not apply) and runs within fixed per-request limits. A field order considers at most 2,000 matches (with a `query`, the 2,000 most relevant; with none, 2,000 in no particular order): when more match, or a limit is reached, the response carries `incompleteResults: true`, and items that belong earlier may be missing.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[SearchRequestOrder]` — The direction of a `sortBy` field order: `asc` (the default) or `desc`. `distance` is ascending only.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Public
<details><summary><code>client.public.<a href="src/vectros/public/client.py">get_public_record</a>(...) -> PublicRecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one public record of an app context, anonymously, by its public identifier. Send a publishable app key as the `k` query parameter. A key that requires tokens also needs a signed token in the `X-Vectros-Public-Token` header. No other credential is accepted. Only the record's public fields are returned. A record that does not exist, is not published, or belongs to another app context returns the same 404.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.public.get_public_record(
    type="type",
    public_id="publicId",
    k="k",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — The record type.
    
</dd>
</dl>

<dl>
<dd>

**public_id:** `str` — The record's public identifier.
    
</dd>
</dl>

<dl>
<dd>

**k:** `str` — A publishable app key of the record's app context.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public.<a href="src/vectros/public/client.py">list_public_records</a>(...) -> PublicRecordPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the public records of a type, anonymously, by one lookup field: send the field's name as a query parameter and the value to list by as its value (for example `city=Lisbon`). The field must be a lookup field the type declares; its name is not a fixed parameter of this operation. Parameters added in later releases will have names that start with `vectros`, which a new field cannot have. For a type published by a field's value, list by that field and a published value. A type published as a projection can also be listed by another lookup field it publishes, and lists only its published records; a field it does not publish returns the same 404 as a type with no public records. Send a publishable app key as the `k` query parameter. A key that requires tokens also needs a signed token in the `X-Vectros-Public-Token` header. A page can be shorter than `limit` while `nextCursor` is not null: keep paging, passing `nextCursor` as `cursor`, until it is null. On a `projection` type listed by a lookup field, a page can come back shorter than `limit` only because of a record that is no longer public, never because of one that was not published. With a key that requires tokens, a page can also be shorter when the token's filters leave out most of the records read for it: one request reads at most 200 records.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.public.list_public_records(
    type="type",
    k="k",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — The record type.
    
</dd>
</dl>

<dl>
<dd>

**k:** `str` — A publishable app key of the type's app context.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The page size, 1 to 40 (default 20).
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The `nextCursor` of the previous page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.public.<a href="src/vectros/public/client.py">search_public_records</a>(...) -> PublicSearchPage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches the public records of one type, anonymously. Send a publishable app key as the `k` query parameter. A key that requires tokens also needs a signed token in the `X-Vectros-Public-Token` header. No other credential is accepted. The type must offer public search in the requested `mode`, and only published records are returned, with their public fields only. A `q` matches any of its words by default; to match every word or the words as a phrase, send `textMode=and` or `textMode=phrase`. Common English words such as `and` and `the` are left out of an `or` or `and` match unless `stopwords=none`. In a `text` search the words also match other forms (`invoice` finds `invoices`, `cafe` finds `café`) unless the type indexes without stemming or `stemming=false`; a `hybrid` search matches them as written unless `stemming=true`. To filter by a field the type marks filterable, send it as `filter.<field>` (for example `filter.city=Lisbon`), once per field, with a value of at most 128 characters; on a `date` field the value is a calendar day `YYYY-MM-DD` in UTC and matches that whole day. On an `instant` field the value is a moment in UTC to the millisecond, `YYYY-MM-DDTHH:MM:SS.sssZ` (for example `2026-11-20T09:30:00.000Z`), and matches that exact moment. On an `array` field an exact filter matches a record when any element matches, an element of a `date` array as a calendar day; a set matches the same way on an array of `string`, `number` or `instant` elements; a range on an `array` field is refused. To filter a filterable `number`, `date` or `instant` field by a range, send `filter.<field>.from` and/or `filter.<field>.to` instead (both inclusive; either alone is open on the other side): a number as a plain decimal in its shortest form (no leading or trailing zero, no plus sign, no `-0`, no exponent), at most 15 digits before and after the point (for example `filter.price.from=10&filter.price.to=20.5`), a date as a calendar day `YYYY-MM-DD` in UTC (for example `filter.day.from=2026-01-01&filter.day.to=2026-01-31`, which includes the whole of January 31), an instant as a moment in that one spelling (for example `filter.startsAt.from=2026-11-20T00:00:00.000Z&filter.startsAt.to=2026-11-20T23:59:59.999Z`, which matches the whole of 20 November: both bounds are inclusive, and a moment cannot be finer than a millisecond). For a bound that leaves its own value out, send `filter.<field>.gt` in place of `.from` or `filter.<field>.lt` in place of `.to`, in the same spelling (for example `filter.price.gt=10&filter.price.lt=20`); on a `date` field `.gt` starts the day after its day and `.lt` ends the day before. A field takes one lower and one upper bound, and a range with no value between its bounds is refused. A filterable `string` or `enum` field takes a range too, in `text` search only (`mode=text`, or left out on a type whose first offered mode is `text`; refused in `semantic` and `hybrid` search): its values are compared character by character, by Unicode code point, so upper case comes before lower case (for example `filter.postcode.from=LS1&filter.postcode.lt=LS3`). A string-range bound is 1 to 128 characters and may contain letters and digits of any alphabet, `_`, `.` and `-` (not first), and is not `AND`, `OR`, `NOT` or `TO` (`to` in any case); a value with spaces or other characters cannot be used as a bound, and nor can one that reads as a number (`10000`, a zero-padded code such as `02134`, `1e5`, `inf`, `infinity` or `nan` in any case), a date (`YYYY-MM-DD`), an IPv4 address (`10.0.0.1`) or `true`/`false`, since a string range compares text only. Bounds are compared in their composed Unicode form (NFC). To match any of several values of a filterable string, enum, number or instant field, send `filter.<field>.in` with 1 to 25 comma-separated values, each at most 128 characters and without a comma, unique and in ascending order (by value when every value is a plain decimal in that shortest form, otherwise in character-code order: `9,010` is in character order, so it is sent `010,9`; for example `filter.city.in=Leeds,York` or `filter.zip.in=9,10`). To leave out the records with a value, send `filter.<field>.ne` with one value, written as for `filter.<field>` (a number in the shortest form a range bound takes), on a filterable string, enum, number, instant or boolean field (for example `filter.city.ne=Leeds`); to leave out the records with any of several values, send `filter.<field>.nin`, written as `filter.<field>.in` is, on a filterable string, enum, number or instant field (for example `filter.city.nin=Leeds,York`); one value may be sent either way. A record with no value for the field is kept by both. Neither applies to a `date` field (a day is a range: use `filter.<field>.from` and `filter.<field>.to`) or an `array` field. At most five fields can have a range, a set or an exclusion, and a field takes only one of `filter.<field>`, a range, `.in`, `.ne` or `.nin`, except a range with `.ne` (for example `filter.price.from=10&filter.price.to=20&filter.price.ne=15`). A search sends at most 100 filter values in all: each exact filter, range bound and `.ne` counts as one, and so does each value of a `.in` or `.nin` set. In a `semantic` or `hybrid` search fewer may fit, because some filters take more than one condition there (a `400` says so); none of them except `filter.<field>` applies to the field a `record`-mode public view publishes by (`publishWhen.field`). There is no total count: while `hasMore` is true, get the next page by adding the number of results you received to `offset` (at most 200). Stop when `hasMore` is false or a page has no results. Any search can carry `incompleteResults: true`: some matches may be missing from the page. A flagged page that has no results is not billed. A search over many large inline payloads can also use reads and extra tokens; see the pricing guide. To list the records that match your filters without searching for text, leave out `q` and send at least one filter or a `publishedAfter`/`publishedBefore` bound. While at most 2,000 index entries match, the results come in a fixed order, the same on every page. If more match, or a search limit stops it, the page carries `incompleteResults: true`. It is billed as one text search and uses 12 tokens of the key's rate limit, plus 1 for each 40 of `offset`. `mode` must be left out or be `text`, and the type must offer `text`. Search, with or without `q`, reaches at most the first 240 results of a request; to read every published record of a type, use its public list (by a lookup field; on a type that publishes by a field, by that field, once per published value), which pages with a cursor. To put the results in the order of a field, send `sortBy` with the id of a filterable `number`, `date` or `instant` field of the type, one of the fields its public view publishes, and optionally `order`: `asc` (the default) or `desc`. Records without a value for the field come last in either direction. With no `q`, records with the same value come in the same order on every page. With a `q`, they are ordered by relevance. For example, `filter.startsAt.from=2026-11-20T09:00:00.000Z&sortBy=startsAt` lists the records that start from that moment, soonest first. `q` is optional with `sortBy`. With `sortBy`, `mode` must be left out or be `text`, and the type must offer `text`. An ordered search is billed as one text search. It uses 12 tokens of the key's rate limit, plus 1 for each 40 of `offset`. It puts at most 2,000 matching index entries in order. With a `q`, these are the most relevant. If more match, or a search limit stops it, the page carries `incompleteResults: true`. Records that belong on the page may then be missing. `sortBy` cannot be sent with `near.lat`, `near.lon` and `near.radius`. In JavaScript, `new Date().toISOString()` gives a moment in this spelling, and `new Date('2026-11-20T00:00:00.000Z').toISOString()` is the first moment of 20 November UTC; the last is `2026-11-20T23:59:59.999Z`. If the type sets `publicView.cacheSeconds` above 0, the edge cache keeps the answer to an identical search for up to that long. An answer to a key that requires tokens is never cached. A page flagged `incompleteResults` is cached only if it has results and is flagged because more than 2,000 index entries match. A bound that changes on every request, such as the current millisecond, makes every search different, so it never hits the cache. Round such a bound, for example to the start of the hour. To search near a place, send `near.lat`, `near.lon` and `near.radius` together, on a type that publishes one location field: with no `q`, the type's published records within the radius are returned nearest first. It is billed as one text search. The type must offer `text`. With a `q`, the radius filters the results, which keep their usual order. Each result then carries `distanceMeters`. To also keep the records that have no location, send `unlocated=include` with a `q`: they keep their place in the usual order and carry no `distanceMeters`. The center is rounded to 3 decimal places (about 110 m) and the radius up to the next of 1, 2, 5, 10, 25, 50, 100 or 200 km. Location search is not available on the Free plan, and needs the Geocoding waiver, signed for the tenant by an owner of the account in the developer portal.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.public.search_public_records(
    k="k",
    type="type",
    slop=2,
    min_similarity="0.5",
    min_text_relevance="0.5",
    near_lat="38.7223",
    near_lon="-9.1393",
    near_radius=5000,
    stemming=True,
    highlight=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**k:** `str` — A publishable app key of the type's app context.
    
</dd>
</dl>

<dl>
<dd>

**type:** `str` — The record type to search.
    
</dd>
</dl>

<dl>
<dd>

**q:** `typing.Optional[str]` — The text to search for, at most 512 characters and 32 words (a word is a run of letters and digits: any other character, `.` and `_` included, separates words). Required, except with `near.*`, a filter, `publishedAfter`/`publishedBefore` or `sortBy`: with `near.*`, leave it out to list the records near a place, nearest first; with at least one `filter.<field>` or publish-time bound, leave it out to list the records that match; with `sortBy` and neither, leave it out to list the type's records in that field's order.
    
</dd>
</dl>

<dl>
<dd>

**mode:** `typing.Optional[str]` — `text`, `semantic` or `hybrid`: one of the modes the type offers. Defaults to the first one it offers that the account allows. With `sortBy` it is `text`.
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — How many results to skip, 0 to 200 (default 0). For the next page, add the number of results you received to this value.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The page size, 1 to 40 (default 20).
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[str]` — The id of a filterable `number`, `date` or `instant` field of the type, one of the fields its public view publishes. Results come in that field's order, records without a value last. `q` is optional with it. `mode` must be left out or be `text`, and the type must offer `text`.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[str]` — `asc` (the default) or `desc`. Needs `sortBy`.
    
</dd>
</dl>

<dl>
<dd>

**text_mode:** `typing.Optional[SearchPublicRecordsRequestTextMode]` — How the words of `q` match in a `text` or `hybrid` search: `or` (any word, the default), `and` (every word) or `phrase` (the words in order). Needs `q`; refused on a `semantic` search.
    
</dd>
</dl>

<dl>
<dd>

**slop:** `typing.Optional[int]` — With `textMode=phrase` only: how many positions apart the words may be, 0 (adjacent, the default) to 10.
    
</dd>
</dl>

<dl>
<dd>

**stopwords:** `typing.Optional[SearchPublicRecordsRequestStopwords]` — `en` (the default) leaves common English words, such as `and`, `the`, `of` and `to`, out of an `or` or `and` match, so they neither widen the match nor have to be present; a `q` made only of such words is searched as sent. `none` keeps every word. Needs `q`; refused with `textMode=phrase`, which always keeps every word, and on a `semantic` search.
    
</dd>
</dl>

<dl>
<dd>

**min_similarity:** `typing.Optional[str]` — On a `semantic` or `hybrid` search with a `q`: the lowest semantic similarity a result may have, from 0.15 (the default, the platform's floor) to 1, with at most 2 decimal places in its shortest form (for example `0.5`, not `0.50`). It can only raise the floor. In a `hybrid` search it removes only results found by meaning alone: a result the keyword match kept (see `minTextRelevance`) is not removed by it. Refused on a `text` search, and with `sortBy`.
    
</dd>
</dl>

<dl>
<dd>

**min_text_relevance:** `typing.Optional[str]` — On a `hybrid` search with a `q`: how much of the keyword match is kept, as the lowest fraction of the best keyword match's relevance a keyword match may have, from 0 to 1 with at most 2 decimal places in its shortest form. The default is 0.3. A lower value keeps more keyword matches (`0` keeps every one) and a higher value fewer, and because the kept keyword matches are combined with the matches by meaning, it can also change the order of the results. Refused on a `text` or `semantic` search, and with `sortBy`.
    
</dd>
</dl>

<dl>
<dd>

**published_after:** `typing.Optional[str]` — Only records published at or after this moment: an instant in UTC, `YYYY-MM-DDTHH:MM:SS.sssZ` (for example `2026-11-20T00:00:00.000Z`) or, on a whole second, `YYYY-MM-DDTHH:MM:SSZ` (for example `2026-11-20T00:00:00Z`, the spelling a result's `publishedAt` has on a whole second). A record's publish time is the `publishedAt` its result carries. Works with or without `q`. With no `q` it filters a listing of the type's records, which comes in no meaningful order (not by publish time) and of which at most the first 240 can be paged (`offset` up to 200, `limit` up to 40): narrow the window or add a filter to reach the rest. Until the type is prepared for it, a search with a publish-time bound answers `400` `PUBLIC_SEARCH_WINDOW_NOT_READY`. A bound that changes on every request never hits the edge cache: round it, for example to the start of the hour.
    
</dd>
</dl>

<dl>
<dd>

**published_before:** `typing.Optional[str]` — Only records published at or before this moment, in the same spelling as `publishedAfter` (for example `2026-11-20T23:59:59.999Z`). Must not be before `publishedAfter`.
    
</dd>
</dl>

<dl>
<dd>

**near_lat:** `typing.Optional[str]` — The latitude of the place to search near, -90 to 90, written as a plain decimal with at most 6 decimal places (for example `38.7223` or `-0.5`; no exponent, no leading `+`, and not `-0`). Send with `near.lon` and `near.radius`.
    
</dd>
</dl>

<dl>
<dd>

**near_lon:** `typing.Optional[str]` — The longitude of the place to search near, -180 to 180, written as a plain decimal with at most 6 decimal places (for example `-9.1393`; no exponent, no leading `+`, and not `-0`). Send with `near.lat` and `near.radius`.
    
</dd>
</dl>

<dl>
<dd>

**near_radius:** `typing.Optional[int]` — The search radius in whole meters, 1 to 200000. Send with `near.lat` and `near.lon`.
    
</dd>
</dl>

<dl>
<dd>

**unlocated:** `typing.Optional[SearchPublicRecordsRequestUnlocated]` — `include` keeps the records with no location in a search near a place, beside those within the radius. Send with `near.lat`, `near.lon`, `near.radius` and a `q`; with no `q` it is refused.
    
</dd>
</dl>

<dl>
<dd>

**stemming:** `typing.Optional[bool]` — `true` also matches other forms of the words of `q` (`dog` finds `dogs`), in records indexed with a stemmed copy; `false` matches them as written. Defaults to `true` in a `text` search and `false` in a `hybrid` one. Needs `q`; refused in a `semantic` search.
    
</dd>
</dl>

<dl>
<dd>

**highlight:** `typing.Optional[bool]` — `true` adds `highlights` to each result: where the words of `q` appear in the result's public text fields, matched the way the search matched them. `false`, or left out, adds none. Needs `q`; refused in a `semantic` search.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Triggers
<details><summary><code>client.triggers.<a href="src/vectros/triggers/client.py">list_trigger_failures</a>(...) -> TriggerFailurePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of trigger executions that failed — what went wrong, whether the platform will retry it, and which of your records and rules were involved. Use this to find automation that has stopped running.

A record appears once per FIRING, not once per attempt: if the platform retries a retryable failure, the same record's `attempts` count rises rather than a new record appearing. **If a retry later succeeds, the record is removed** — so this endpoint describes what is currently broken, not a permanent history. Records also expire 30 days after the firing first failed.

`detail` is safe to surface to your own users: it carries only your own content (a script's own thrown message) or public API vocabulary, never platform internals. For `INTERNAL_ERROR` it is absent and a `correlationId` is returned instead — quote that to support.

Scoped to your account and app context, derived from your token — never from input. Requires the `triggers:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.triggers.list_trigger_failures(
    rule_id="3b1c9f2e7a5d8410f6c2e9a1b7d4038f5e6a91c2d7f0b3a4586c9e2f1d0a7b3c",
    category="SCRIPT_ERROR",
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rule_id:** `typing.Optional[str]` — Return only failures of this trigger rule.
    
</dd>
</dl>

<dl>
<dd>

**category:** `typing.Optional[str]` — Return only failures in this category (e.g. `SCRIPT_ERROR`, `TIMEOUT`, `AUTHORIZATION_DENIED`). Case-insensitive.
    
</dd>
</dl>

<dl>
<dd>

**retryable:** `typing.Optional[bool]` — Return only failures the platform will retry (`true`) or will not (`false`).
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[str]` — Return only failures that first occurred at or after this ISO-8601 UTC timestamp.
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[str]` — Return only failures that first occurred before this ISO-8601 UTC timestamp.
    
</dd>
</dl>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of failures to return per page. Must be between 1 and 100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/vectros/triggers/client.py">rerun_trigger_failure</a>(...) -> TriggerFailureResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts one failed run of a `CREATE` rule again, once its cause is fixed. The script gets the record as it is now, with the rule, the script version and the permissions that are in force now. The answer comes before the run: if the run succeeds, the failure entry is removed; if it fails, the entry shows the new reason and `rerunRequestedAt` is gone. If by then the rule no longer fires on `CREATE` for this type, the record is gone or triggers are turned off, nothing runs: `rerunRequestedAt` is gone and the old reason stays.

**A start is tried once.** The platform does not wait at a rate or concurrency limit and does not retry a failure; start it again yourself. If the platform itself is interrupted during the run, the script can run twice.

**A call the first run already made can be made again.** It carries the same `Idempotency-Key` while its destination, method, path, query, body and position among the run's calls are unchanged. After an `INTERNAL_ERROR`, first check whether the first run's writes are there.

Costs 0.06 credits for each accepted request, plus the run at the usual price.

Requires the `triggers:u` scope, and permissions that cover the rule's own.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.triggers.rerun_trigger_failure(
    id="9f3c1e7b2a5d8460c1e9a7b4d20f8365e4a1c9d2b7f03a4e586c9e2f1d0a7b3c",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The failure entry's id.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/vectros/triggers/client.py">list_triggers</a>(...) -> TriggerRulePage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of your trigger rules, newest first. Results are returned as a `{data, nextCursor}` envelope — pass `nextCursor` as `startFrom` to fetch the next page. Requires the `triggers:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.triggers.list_triggers(
    start_from="b3BhcXVlLWN1cnNvci1mcm9tLXRoZS1wcmV2aW91cy1wYWdl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start_from:** `typing.Optional[str]` — Pagination cursor. Pass the `nextCursor` returned by the previous page to fetch the next page; omit it for the first page. The cursor is **opaque** — echo it back unchanged.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of trigger rules to return per page. Must be between 1 and 100; defaults to 20.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/vectros/triggers/client.py">create_trigger</a>(...) -> TriggerRuleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Declares a new trigger rule, or (with `?upsert=true`) reconciles an existing one of the same name to the submitted shape. Once declared, the rule fires: a record write on the named schema, or the rule's schedule, dispatches the referenced script, which runs asynchronously under this rule's own grant. Because that grant is executed, a scoped credential may not declare a trigger whose grant exceeds its own — such a request is rejected with a `403`, and a `roleIds` entry that does not resolve in this context with a `400`. Requires the `triggers:c` scope (also `triggers:u` when `?upsert=true` matches an existing row). `name`, `scriptRef`, `fields`, exactly one of `firingSource` or `schedule`, and exactly one of `scopes` or `roleIds` are required when declaring a rule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi, ScriptRefRequest

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.triggers.create_trigger(
    name="on-intake-create",
    script_ref=ScriptRefRequest(
        name="notify-assignee",
        version="3",
    ),
    fields=[
        "status",
        "assignee"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Your own identifier for the trigger rule, unique within your app context. Must be 1-64 characters of letters, digits, underscores ('_'), and hyphens ('-'). Required when declaring a rule. Immutable once created; ignored on update.
    
</dd>
</dl>

<dl>
<dd>

**script_ref:** `ScriptRefRequest` 
    
</dd>
</dl>

<dl>
<dd>

**fields:** `typing.List[str]` — REQUIRED on create: the record fields this rule projects into its script's `input.record` — and, on an UPDATE firing, `input.previous` (the same fields from the row before the write). On a DELETE firing `input.record` carries these fields from the deleted row, which is the only way a script can see anything of it. Send an empty list to project nothing beyond the record's identity (`input.recordId`). Every entry must name a field the schema keeps INLINE — declared `inline: true`, `filterable`, or as a lookup field — and not `sensitive`; anything else is rejected with a 400 listing the projectable fields, and a schema update that would un-inline a field a rule still projects is refused. A field the record does not carry is simply absent (`undefined`), never null. Together, `record` and `previous` are limited to 224 KB serialised; a firing whose projected input exceeds that is not run and is recorded as an `INPUT_TOO_LARGE` failure naming the size. A rule that declares fields must be able to READ every record it fires on: its grant must hold a records:r clause covering the schema's type (a grant with no read at all is rejected), and that clause may not carry a literal data_scope constraint (a `${{ input.userId }}` / `${{ input.scope.<namespace>}}` placeholder is fine — it is the firing record's own value), or the rule is rejected with a 400; and if at execution the rule's grant cannot read the firing record, `record` and `previous` are delivered as empty objects. On UPDATE (PUT), omitting this field leaves the trigger's existing declaration unchanged.
    
</dd>
</dl>

<dl>
<dd>

**upsert:** `typing.Optional[bool]` — When `true`, if a trigger rule with the same `name` already exists it is reconciled to the submitted shape instead of being returned unchanged. Defaults to `false`. Requires the `triggers:u` scope in addition to `triggers:c`.
    
</dd>
</dl>

<dl>
<dd>

**firing_source:** `typing.Optional[FiringSourceRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**schedule:** `typing.Optional[ScheduleRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**paused:** `typing.Optional[bool]` — Stops a rule that has a `schedule` without deleting it. A run already in progress finishes; one that has not started, or is waiting to be tried again, is dropped. When you set it back to false the rule continues from its next scheduled time, and does not make up times that passed while it was paused. Omit it to keep the current value, including on `POST ?upsert=true`; a new rule is not paused. Not supported with `firingSource`.
    
</dd>
</dl>

<dl>
<dd>

**role_ids:** `typing.Optional[typing.List[str]]` — Role composition — the trigger's principal is granted each named role's clauses, concatenated in the order listed. Mutually exclusive with 'scopes'; provide exactly one.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `typing.Optional[typing.List[ScopeClause]]` — Inline scope clauses granted to this trigger's principal — the same shape a role's own clause list carries. Mutually exclusive with 'roleIds'; provide exactly one.
    
</dd>
</dl>

<dl>
<dd>

**manifest:** `typing.Optional[typing.List[str]]` — Optional operation manifest: the host-object verbs this trigger's script may call (e.g. 'records.update'), narrowing its grant further for this usage only. ENFORCED at execution: a verb outside the manifest is refused even when the grant would allow it. An entry is '<namespace>.<verb>': 'records.' and 'entities.' offer create/get/update/delete/query/lookup, and 'records.' also offers 'increment', 'setIf', 'deleteIf' and 'check'; 'documents.' offers the same six plus 'text'; 'folders.' offers create/get/update/delete/query; 'search.' offers 'content'. 'http.request' can also be listed; a script can call it only when its version declares it in `optInOperations`. An unrecognized entry is rejected with a 400 listing the recognized set. On CREATE, omitting this field (or sending an empty list) means no manifest (the full grant applies). On UPDATE (PUT), omitting this field leaves the trigger's EXISTING manifest unchanged — it does NOT clear it; send an explicit empty list ([]) to remove a manifest restriction and return to the full grant.
    
</dd>
</dl>

<dl>
<dd>

**principal_id:** `typing.Optional[str]` — The service user this rule runs as, as `usr_<user id>`. It must have an active access profile in this app context. Required for a rule with a `schedule`; a rule with a `firingSource` is accepted without it, but every run fails as `PRINCIPAL_UNRESOLVED`. The CLI sets it for a trigger declared in a blueprint; set it yourself for a rule you create through the API.
    
</dd>
</dl>

<dl>
<dd>

**provisioned_by:** `typing.Optional[str]` — The name of the blueprint that provisions this trigger. Set by `vectros bootstrap --blueprint` so that a later apply of the SAME blueprint can safely delete a trigger you have removed from it, and so that a trigger belonging to another blueprint — or hand-authored through this API — is never deleted by someone else's apply. Leave it unset for a trigger you manage yourself. Immutable once set: to move a trigger between blueprints, delete it and re-create it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/vectros/triggers/client.py">get_trigger</a>(...) -> TriggerRuleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a single trigger rule by its ID. Requires the `triggers:r` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.triggers.get_trigger(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/vectros/triggers/client.py">update_trigger</a>(...) -> TriggerRuleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing trigger rule in place. The rule's resulting grant must be within your own granted scope — including a grant you did not change, because a trigger's other fields (its `scriptRef`, its `principalId`) determine what that grant executes. `name`, `principalId` and `provisionedBy` are immutable once set. Requires the `triggers:u` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.triggers.update_trigger(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Your own identifier for the trigger rule, unique within your app context. Must be 1-64 characters of letters, digits, underscores ('_'), and hyphens ('-'). Required when declaring a rule. Immutable once created; ignored on update.
    
</dd>
</dl>

<dl>
<dd>

**firing_source:** `typing.Optional[FiringSourceRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**schedule:** `typing.Optional[ScheduleRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**paused:** `typing.Optional[bool]` — Stops a rule that has a `schedule` without deleting it. A run already in progress finishes; one that has not started, or is waiting to be tried again, is dropped. When you set it back to false the rule continues from its next scheduled time, and does not make up times that passed while it was paused. Omit it to keep the current value, including on `POST ?upsert=true`; a new rule is not paused. Not supported with `firingSource`.
    
</dd>
</dl>

<dl>
<dd>

**script_ref:** `typing.Optional[ScriptRefRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**role_ids:** `typing.Optional[typing.List[str]]` — Role composition — the trigger's principal is granted each named role's clauses, concatenated in the order listed. Mutually exclusive with 'scopes'; provide exactly one.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `typing.Optional[typing.List[ScopeClause]]` — Inline scope clauses granted to this trigger's principal — the same shape a role's own clause list carries. Mutually exclusive with 'roleIds'; provide exactly one.
    
</dd>
</dl>

<dl>
<dd>

**manifest:** `typing.Optional[typing.List[str]]` — Optional operation manifest: the host-object verbs this trigger's script may call (e.g. 'records.update'), narrowing its grant further for this usage only. ENFORCED at execution: a verb outside the manifest is refused even when the grant would allow it. An entry is '<namespace>.<verb>': 'records.' and 'entities.' offer create/get/update/delete/query/lookup, and 'records.' also offers 'increment', 'setIf', 'deleteIf' and 'check'; 'documents.' offers the same six plus 'text'; 'folders.' offers create/get/update/delete/query; 'search.' offers 'content'. 'http.request' can also be listed; a script can call it only when its version declares it in `optInOperations`. An unrecognized entry is rejected with a 400 listing the recognized set. On CREATE, omitting this field (or sending an empty list) means no manifest (the full grant applies). On UPDATE (PUT), omitting this field leaves the trigger's EXISTING manifest unchanged — it does NOT clear it; send an explicit empty list ([]) to remove a manifest restriction and return to the full grant.
    
</dd>
</dl>

<dl>
<dd>

**fields:** `typing.Optional[typing.List[str]]` — REQUIRED on create: the record fields this rule projects into its script's `input.record` — and, on an UPDATE firing, `input.previous` (the same fields from the row before the write). On a DELETE firing `input.record` carries these fields from the deleted row, which is the only way a script can see anything of it. Send an empty list to project nothing beyond the record's identity (`input.recordId`). Every entry must name a field the schema keeps INLINE — declared `inline: true`, `filterable`, or as a lookup field — and not `sensitive`; anything else is rejected with a 400 listing the projectable fields, and a schema update that would un-inline a field a rule still projects is refused. A field the record does not carry is simply absent (`undefined`), never null. Together, `record` and `previous` are limited to 224 KB serialised; a firing whose projected input exceeds that is not run and is recorded as an `INPUT_TOO_LARGE` failure naming the size. A rule that declares fields must be able to READ every record it fires on: its grant must hold a records:r clause covering the schema's type (a grant with no read at all is rejected), and that clause may not carry a literal data_scope constraint (a `${{ input.userId }}` / `${{ input.scope.<namespace>}}` placeholder is fine — it is the firing record's own value), or the rule is rejected with a 400; and if at execution the rule's grant cannot read the firing record, `record` and `previous` are delivered as empty objects. On UPDATE (PUT), omitting this field leaves the trigger's existing declaration unchanged.
    
</dd>
</dl>

<dl>
<dd>

**principal_id:** `typing.Optional[str]` — The service user this rule runs as, as `usr_<user id>`. It must have an active access profile in this app context. Required for a rule with a `schedule`; a rule with a `firingSource` is accepted without it, but every run fails as `PRINCIPAL_UNRESOLVED`. The CLI sets it for a trigger declared in a blueprint; set it yourself for a rule you create through the API.
    
</dd>
</dl>

<dl>
<dd>

**provisioned_by:** `typing.Optional[str]` — The name of the blueprint that provisions this trigger. Set by `vectros bootstrap --blueprint` so that a later apply of the SAME blueprint can safely delete a trigger you have removed from it, and so that a trigger belonging to another blueprint — or hand-authored through this API — is never deleted by someone else's apply. Leave it unset for a trigger you manage yourself. Immutable once set: to move a trigger between blueprints, delete it and re-create it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/vectros/triggers/client.py">delete_trigger</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes one trigger rule by ID. Requires the `triggers:d` scope: without it, or when another rule refuses the delete, the answer is a `403` and nothing is deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from vectros import VectrosApi

client = VectrosApi(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.triggers.delete_trigger(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>


# Erupt IAM Identity & Access <Badge type="tip" text="v2.5.0+" />

erupt-iam layers identity and access governance on top of the open-source erupt-upms: password policy, login risk control, session ceilings, mandatory MFA, passkeys, LDAP / AD / DingTalk / WeCom / Feishu directory sync, a SCIM 2.0 server, plus field and data (row) permissions per role, delegated admins, an access inspector, and fields added to code models at runtime. Everything is configured in admin pages, **without touching your code**; the sign-in rules are enforced on every login path through the `LoginPolicy` extension point of erupt-upms.

> Minimum version: **2.5.0** (erupt-iam is first released with 2.5.0)

:::tip Commercial Module
**Includes**: Full source code · New versions free forever (update frequency and years of maintenance not guaranteed) · Technical support · Priority Erupt-related support · Reasonable feature requests get priority consideration
**License**: No license key needed · Reusable across projects · Commercial use allowed
**Limitation**: Redistribution and secondary open-sourcing are prohibited; deliver only the compiled product to clients, not the module source
:::

<a href="https://www.erupt.xyz/?utm_source=docs&utm_medium=banner&utm_campaign=pro#!/pro" target="_blank">
  <img src="/pro/cta-en.svg" width="900" alt="View Erupt Pro pricing and purchase process">
</a>

Officially produced and maintained by the open-source Erupt framework team ([GitHub 3k+ ★](https://github.com/erupts/erupt) · [Gitee 5k+ ★](https://gitee.com/erupt/erupt)). Delivered as source code, ready for deep customization.

---

## Installation

```xml
<dependency>
  <groupId>xyz.erupt</groupId>
  <artifactId>erupt-iam</artifactId>
  <version>2.5.0</version>
</dependency>
```

Requires erupt **2.5.0** (the module depends on `erupt-upms`, at the same version as erupt). It auto-configures on startup and adds its own **Identity & Access** root menu.

[Added fields](#added-fields) are designed in the visual designer, so they need [erupt-designer](/en/modules/erupt-designer) on the classpath as well (an optional dependency of erupt-iam). Without it everything else works; only the Added fields menu is missing.

Every rule of the **Security Policy** form defaults to off: until that form is saved, sign-in behaves exactly as before.

## Menus

| Menu (Identity & Access) | What it does |
| --- | --- |
| **Access Inspector** | Pick a user to see which menus they open, the field access and row reach on each model, and which role each comes from; or pick a menu to see who opens it. See [Access Inspector](#access-inspector) |
| **Model settings** | A tabbed menu: **Added fields**, **Field permissions**, **Data permissions**; each tab is a menu of its own and is granted separately. See [Model Config](#model-config) |
| **Delegated Admin** | Narrows the users an administrator of a role manages and the roles they hand out. See [Delegated Admin](#delegated-admin) |
| **Security Policy** | A step-by-step form: password, login risk, session & login, MFA. See [Security Policy](#security-policy) |
| **Passkeys** | The passkeys users added for themselves; administrators can only remove one (say, for a lost device). See [Passkeys](#passkeys) |
| **Directory Source** | LDAP / AD / DingTalk / WeCom / Feishu sync into erupt's organizations and users. See [Directory Sync](#directory-sync) |
| **Directory Sync Log** | Hidden by default, opened from a directory source row. See [Sync log](#sync-log) |
| **SCIM Token** | Bearer credentials for Okta, Microsoft Entra ID and others to call `/scim/v2`. See [SCIM 2.0](#scim-2-0) |

The security configuration models (security policy, directory sources, SCIM tokens, field / data permissions, delegated admins, passkeys) all carry `@Power(ai = false)`: an AI agent (for example an erupt-ai MCP call) can neither read nor change them.

## Security Policy

**Identity & Access → Security Policy** is a single-row form filled in four steps. A save takes effect at once (the policy has a 30-second read cache on the login path, cleared on save).

![Security Policy](/iam/security-policy.png)

### Password policy

Applies wherever a password is set: the self-service change, the admin password reset, the new-user form, and SCIM user create / update.

| Field | Description |
| --- | --- |
| Minimum Length | 0 disables the length rule |
| Require Lowercase / Uppercase / Digit / Special Character | Four independent switches |
| Max Age (days) | A password older than this does **not** refuse the login; the user is walked through the built-in change-password flow at the next login (`resetPwd` is raised). 0 disables the rule |
| History Count | A new password may not repeat the last N archived ones (up to 24); 0 disables the rule. After each accepted change the superseded password (hash + salt) is archived in `e_iam_password_history` |

### Login risk

Checked against the request's source **before** the account is looked up; any match refuses the login:

| Field | Description |
| --- | --- |
| IP Blacklist | Addresses or CIDRs, one per line or comma separated; a match refuses outright |
| IP Whitelist | Matching addresses **skip** the time window and region checks; the login lock still applies |
| Allowed Time Windows | Several windows, in server time, each optionally limited to some weekdays (none selected means every day). An end not after the start wraps past midnight and belongs to the day it starts on: Friday 22:00–06:00 admits Saturday 03:00. No window at all means always |
| Denied Regions | One keyword per line, matched as a substring of the region ip2region resolves, e.g. a country or province name; an address without a resolved region is never denied by region |
| Max Sessions Per User | Live sessions an account may hold; 0 disables the rule |

The order is blacklist → whitelist → time windows → regions. The session ceiling is checked before a token is issued: once the account's live sessions reach it, **every other session of the account is logged out** and the new one is kept (live tokens carry no creation order, so the oldest alone cannot be picked). A ceiling of 1 therefore behaves as "single session", a higher one as "newest wins".

### Session & login

This step **overrides erupt-upms login settings at runtime**; a blank field keeps the value from the configuration file, and no restart is needed:

| Field | Overrides |
| --- | --- |
| Session Minutes | `erupt.upms.expire-time-by-login`: idle time before a session ends, renewed on activity |
| Login Lock | `erupt.upms.login-lock.enable`: on / off / blank |
| Failures Before Lock | `erupt.upms.login-lock.max-failures` |
| Lock Minutes | `erupt.upms.login-lock.lock-minutes` |
| Failures Before Captcha | `erupt-app.verify-code-count`; 0 shows the captcha on every login |
| Initial Password Prompt | `erupt-app.reset-pwd-prompt`: on / off / blank |

The overrides go through the `UpmsSettingsOverride` extension point of erupt-upms (`SessionSettingsOverride` in this module); each method answering `null` means "keep the configuration".

### MFA and passkey requirement

| Field | Description |
| --- | --- |
| Require MFA | A user without a bound authenticator gets no session; the message says the account must bind multi-factor authentication first. Read-only while `erupt-app.mfa.enable` is off |
| Required Roles | Only users holding one of these roles are bound by Require MFA; empty means all users |
| Require Passkey | Users who have a passkey must sign in with it, see [Requiring passkeys](#requiring-passkeys) |
| Passkey Roles | Only users holding one of these roles are bound by Require Passkey; empty means all users |

Require MFA is checked when the token is issued, so the password path, the MFA ticket exchange and single sign-on all answer to it. Whether MFA is available at all follows `erupt-app.mfa.enable` alone: with it off nobody can bind an authenticator, so Require MFA turns read-only in the form rather than switch on a rule nobody could meet. A passkey sign-in is two factors in itself (the device, plus fingerprint / face / PIN on it), so it is not asked for MFA. Binding and resetting authenticators is covered in [User Management → Two-Factor Authentication](/en/modules/erupt-upms/user#two-factor-authentication-mfa).

## Passkeys

Built on WebAuthn (webauthn4j): users create a passkey on their own device and then **sign in with it alone**, without account and password. The server keeps only the public key; signing and the fingerprint / face / PIN check happen in the browser and on the device.

![Passkeys](/iam/passkeys.png)

- Only **discoverable credentials** (resident keys) with **user verification required**, so one passkey sign-in covers both factors
- Algorithms: ES256, EdDSA, RS256; no attestation (`none`)
- Each challenge is valid for 5 minutes and answers once

On startup the module registers the frontend prop `erupt-iam-passkey`, which puts the passkey button on the login page and passkey management in the user menu; systems without the module are unaffected.

### Signing in with a passkey

On the login page the user chooses the passkey sign-in, the browser offers the passkeys it holds for the site, and after verifying on the device the user is signed in. The server checks the challenge, the origin, the relying party, the user-verification flag and the signature, then updates the sign count and the last-used time.

A passkey sign-in passes the same checks as a password sign-in: the account status, the `LoginPolicy` checks before login (IP blacklist, time windows, regions) and before the token is issued (session ceiling and the rest). Credential ids are unique across tenants: the credential first tells which tenant it belongs to, then the check runs as that tenant, and a tenant user gets a tenant session through erupt-tenant's tenant login.

### Managing your own passkeys

Signed in, users open Passkeys from the user menu at the top right to list (name, created, last used), add and remove their own passkeys. A new passkey can be named (up to 60 characters, `Passkey` by default); a device never gets a second passkey for the same account.

Administrators see every user's passkeys under **Identity & Access → Passkeys** but can **only remove** them, never add or edit: a credential can only come from the user's own device. When a user loses a device, an administrator removes it there.

| Endpoint | Description |
| --- | --- |
| `GET /erupt-api/iam/passkey/mine` | The current user's passkeys (no key material) |
| `GET /erupt-api/iam/passkey/status` | Whether the policy wants the current user on a passkey, and how many they have |
| `POST /erupt-api/iam/passkey/register-options` / `register` | Add a passkey: fetch the `navigator.credentials.create` options, then post the result |
| `POST /erupt-api/iam/passkey/remove/{id}` | Remove one of your own passkeys |
| `POST /erupt-api/iam/passkey/sign-in-options` / `sign-in` | Passkey sign-in: fetch a ticket and a challenge, then post the signature; no session needed |

### Requiring passkeys

With Require Passkey on in the security policy, users in scope:

- **who already have a passkey** can sign in with it only: the password, the MFA ticket exchange and single sign-on are refused
- **who have none yet** may sign in by password, but the frontend keeps them on the add-passkey dialog until they add one
- cannot remove their **last** passkey while the policy holds

### Relying party and origins

The relying party id (rpId) defaults to the request's host name. To share passkeys across sub-domains, set it explicitly:

```yaml
erupt:
  iam:
    passkey:
      rp-id: example.com
```

An origin is accepted when its host is the rpId or a sub-domain of it, over https; plain http is accepted only on `localhost` / `127.0.0.1`, for local development.

:::warning
Passkeys are bound to the domain. After the site moves to another domain (or rpId), existing passkeys no longer work there and users need to add new ones.
:::

## Directory Sync

**Identity & Access → Directory Source**: each row is one identity source whose organizations and people are synchronized into erupt's organization and user tables. Five types: LDAP, Active Directory, DingTalk, WeCom, Feishu.

| Field | Description |
| --- | --- |
| Type | LDAP / Active Directory / DingTalk / WeCom / Feishu |
| Enabled | A disabled source takes no part in scheduled syncs |
| URL | For LDAP `ldap://host:389` or `ldaps://host:636`; for the IM platforms optional, overriding the API base (tests, private gateways) |
| Base DN / Bind DN / Bind Password | The LDAP connection credentials; the IM platforms reuse two of these columns: **Bind DN holds the AppKey (DingTalk) / CorpId (WeCom) / AppId (Feishu)**, Bind Password the matching app secret |
| User Base DN / User Filter / Attribute Mapping | LDAP only, see below |
| Sync Organizations | Build the erupt organization tree from the source's departments / org units |
| Org Base DN / Org Filter | LDAP only |
| Default Role | Granted to every user the sync creates |
| Missing Users | What happens to users the directory no longer lists: **Disable** (`DISABLE_MISSING`, default) or **Ignore** (`IGNORE_MISSING`) |
| Interval (min) | Scheduled sync interval in minutes; 0 means manual only |
| Last Sync / Last Status | Read-only, written by the sync |

Row operations:

- **Sync Now**: run once, right away
- **Dry Run**: build exactly the same change list and write nothing, to check before going live

A source never runs twice at once: the scheduler and a manual click share one guard, and a click during a run is told it is already running.

The sync means the same for every type:

- An account in the directory but not in erupt: a user is created with an **unusable random password**; the user signs in after an administrator resets it, through the self-service reset, or through [erupt-sso](/en/modules/erupt-sso)
- An existing account: matched by account and adopted by the source; name, email, phone and organization are updated when they changed
- A person switched off in the directory: the erupt account is disabled and its sessions end
- With Missing Users set to Disable, **only accounts this source created or adopted** are disabled when they disappear from the directory; accounts created by hand in erupt are never touched
- Disabling keeps the row and the audit trail; users are never deleted

### LDAP and Active Directory

A blank user filter, org filter or attribute mapping is filled with the type's default on save:

| | LDAP | Active Directory |
| --- | --- | --- |
| User Filter | `(objectClass=inetOrgPerson)` | `(&(objectCategory=person)(objectClass=user))` |
| Org Filter | `(objectClass=organizationalUnit)` | `(objectClass=organizationalUnit)` |
| Attribute Mapping | `{"account":"uid","name":"cn","email":"mail","phone":"mobile"}` | `{"account":"sAMAccountName","name":"displayName","email":"mail","phone":"telephoneNumber"}` |

A blank User Base DN or Org Base DN falls back to the Base DN. The attribute mapping is JSON keyed by `account`, `name`, `email`, `phone`; broken JSON falls back to `uid / cn / mail / mobile` rather than stopping the sync. Users are filed under the org unit with the longest matching DN. On AD a disabled account (the disable bit of `userAccountControl`) counts as switched off; plain LDAP has no status attribute, so departures there are caught only by Missing Users.

### DingTalk, WeCom and Feishu

The platform field names are fixed in code; Attribute Mapping applies to LDAP only. The sync queries the platform's member list department by department, builds erupt organizations from the platform's org tree, and files a member of several departments under the first (or main) one.

- **DingTalk**: the member list carries no active flag, so departures are caught only with Missing Users = Disable
- **WeCom**: `status=2` counts as switched off
- **Feishu**: deleted, frozen and deactivated members count as switched off

### Sync log

Every run (dry runs and failed runs included) leaves one row: accounts created, updated and disabled, errors, status (`SUCCESS` / `PARTIAL` / `FAILED`), message, start and end time, and whether it was a dry run.

Click **Sync Log** on a directory source row to see that source's runs. The **Directory Sync Log** menu is hidden by default and exists for granting: give it to a role and the role can read the log. Rows are read-only and exportable; the super administrator can delete them.

## SCIM 2.0

erupt-iam serves SCIM 2.0, so identity providers such as Okta and Microsoft Entra ID can push users and groups into erupt.

1. Under **Identity & Access → SCIM Token** add a row: name it after the identity provider and choose a **Bound User**. The token is generated on save; the **Rotate Token** row operation replaces it at any time
2. In the identity provider, set the SCIM URL to `https://<your-host>/scim/v2` with Bearer token authentication

The SCIM URL sits outside `/erupt-api/**`: no erupt session applies, only the Bearer token. Every request runs as the bound user, so the users and roles it creates land in the bound user's tenant. A locked token row or a disabled bound user answers 401, exactly like a wrong token.

| Resource | Supported |
| --- | --- |
| `/ServiceProviderConfig`, `/Schemas`, `/ResourceTypes` | Discovery |
| `/Users` | List, pagination (`startIndex` / `count`, default 100, at most 1000), filter, create, PUT, PATCH, DELETE |
| `/Groups` | List, create, PUT, PATCH (membership); DELETE answers 409 |

Mapping and behavior:

- `userName` ↔ account, `displayName` / `name.givenName` ↔ name, `emails` ↔ email, `phoneNumbers` ↔ phone, `active` ↔ account status
- One filter form is supported: `attribute eq "value"`, e.g. `userName eq "alice"`
- A `password` sent on create goes through the [password policy](#password-policy) too
- `userName` cannot be changed: the account is erupt's stable identity for a user
- Setting `active` to false disables the account and ends its sessions
- DELETE on a user is a **soft delete**: the account is disabled, its sessions end and `#deleted-<id>` is appended to the account to free the userName; the row stays, and the provider may re-create the same `userName` right away
- A group is an erupt role and its members are the users holding it. Roles also carry menu grants the provider knows nothing about, so deleting a group is refused (409); manage membership in the provider instead

## Model Config

**Identity & Access → Model settings** is a tabbed menu gathering the three model-level settings:

| Tab | What it does |
| --- | --- |
| Added fields | Add fields to code models at runtime (needs erupt-designer) |
| Field permissions | Which fields of a model a role's users see hidden, masked, read-only or required |
| Data permissions | Which rows of a model a role's users can see and act on |

Each tab is a menu of its own and can be granted separately in role management.

### Added fields

Add fields to models written in code **at runtime**, with no code change and no redeploy. The model class must carry erupt core's `@EruptExtensible`:

```java
@EruptExtensible
@Erupt(name = "Customer")
@Table(name = "t_customer")
@Entity
public class Customer extends BaseModel {
    // the fields declared in code stay as they are
}
```

The erupt-upms user, organization, post and role models already carry `@EruptExtensible`.

The Added fields list shows every extensible model by itself (model code, table, code fields, added fields, last publish time); rows are never added or removed by hand. The **Design** row operation opens the designer in extend mode: the code fields are shown read-only and new fields are appended after them; **a publish takes effect at once**.

- A new field is stored in a column added to **the model's own table**, named by the system (`x_1`, `x_2`, …) and never reused; it then works in lists, forms, search and sorting like a field declared in code
- Scalar types only: input, textarea, number, slider, rate, boolean, date, choice, tags, attachment, color, HTML editor, Markdown, code editor; no relations
- A table only **gains columns**: removing or switching off an added field leaves its column and data in place
- A published field keeps its storage type
- Designs are stored in the main database and loaded on every start; when one node of a cluster publishes, the other nodes are notified and follow. A table's columns are the same for every tenant, so the added fields are too

### Field Permissions

**Model settings → Field permissions** has the role tree on the left (a role must be selected); choose a model in the search bar and the page shows that role's **fields × scenes matrix** on the model, each cell one access.

![Field permission matrix](/annotation/vis-matrix.png)

Only the **exceptions** are stored: a field with no entry in a scene is fully open to the role there.

| Scene | Meaning |
| --- | --- |
| List | The table and every view drawn from it, with search, sort and totals |
| Detail | One record opened to read, or the values an edit form starts from |
| Export | The rows written to a file |
| Add | A record being added |
| Edit | A stored record being changed |

| Access | Meaning | Scenes |
| --- | --- | --- |
| Hidden | The field is gone, value and all; in a writing scene the form leaves it out and a submitted value is not accepted | All |
| Masked | Shown with its value masked, never searched, sorted or totalled; closed to writes | All but Add |
| Read-only | Shown in full, closed to writes | Add, Edit |
| Required | Open and may not be left empty | Add, Edit |

:::warning
Hiding in some scenes only is not secrecy: hidden in the list but shown in the detail, the user still sees the field by opening the record. To keep a field from a role entirely, hide it in List, Detail and Export.
:::

### Data Permissions

**Model settings → Data permissions** has the role tree on the left: pick a role and the list shows its rules, and a rule added belongs to it. One rule = model + scope + owner field + field conditions, and a role has one rule per model.

The models offered are **the models a menu opens** (field permissions offer the same): models that only serve a page (the form of a dialog, the rows of a sub-table, a picker) are left out and follow the rules of the page that opens them. The **owner field** is a to-one reference to a user or to an organization, which says whose a row is. A rule on All rows needs none; a model without one can only take All rows, narrowed by field conditions.

![Data Permissions](/iam/data-permission.png)

| Scope | Rows reached |
| --- | --- |
| Own rows only | Rows whose owner field points at the user (needs an owner field pointing at a user) |
| Own rows and subordinates | The user's own, plus those of users in the same organization on a post of lower weight (needs a user owner field; a user without an organization or post reaches their own only) |
| Own organization | Rows of the user's organization |
| Own organization and below | Rows of the user's organization and every one under it |
| Own and managed organizations | Own organization and below, plus the organizations the user heads or supervises, with every one under them |
| Chosen organizations | The organizations the rule names, wherever the user belongs |
| All rows | Unrestricted |

With an owner field pointing at a user, a row belongs to that user's organization; pointing at an organization, the organization itself is used. A rule whose owner field the model no longer has reaches no rows.

#### Field conditions

Within its scope a rule can narrow further by the model's fields, for instance "sales see the contracts of their organization **whose status is Open**":

- **Field conditions**: any number of them, each a condition field, a comparison and a value; a row has to **meet every one**. Comparisons: equals, does not equal, greater / less than (or equal), one of, none of, contains, does not contain, is empty, is not empty. *One of* / *none of* take several values as tags, *is empty* / *is not empty* take none, and dates are written `2026-01-31`
- **Condition expression**: for `or`, brackets or several fields at once, written by field name, e.g. `status = 'OPEN' and (amount > 100 or region in ('A', 'B'))`; it reads `= != > >= < <= like in is null`, `and or not` and brackets. Filled in together with field conditions, both have to hold

A condition compares the model's own plain columns: text, numbers, booleans, dates / times and enums stored by name (`@Enumerated(STRING)`); references, collections and `@Transient` fields cannot be compared. Saving checks each one: the field exists, the comparison suits its type (a boolean only equals or does not), the value reads as the field's type, a choice field's value is one of its options, and the query runs once.

The values **never enter the SQL**: the rule keeps them as rows of its own, and the query reads them from there by position, each cast to the type of the field it is compared with, so whatever a value holds stays a value. The [Access Inspector](#access-inspector) lists a role's field conditions after its row reach.

### Several roles

erupt-upms decides how the rules of a user's roles meet; erupt-iam only says what one role restricts:

- **The super administrator is never restricted**
- **Which roles have a say**: the user's active roles that open the model (hold a menu of it); when none opens it (a sub-table, say), every active role has a say
- **Field access: the most lenient wins**, scene by scene: if any role with a say leaves the field unrestricted, it is open; otherwise the most lenient access holds (Required > Read-only > Masked > Hidden)
- **Data reach: the union**: the reaches of the roles add up; any role reaching All rows lifts the restriction
- A role without a data rule on a model keeps the reach the model's class gives it: models extending `LookerSelf` / `LookerOrg` / `LookerPostLevel` keep theirs, any other model is unrestricted

Rules hold from the **next request** on, without a new sign-in, on every path: list, detail, export, reference pickers, saving, and the check an id passes before its record is opened, changed or deleted. Rules are deleted with their role and are tenant-scoped.

## Access Inspector

**Identity & Access → Access Inspector** answers "what can this person actually reach, and why":

![Access Inspector](/iam/access-inspector.png)

- **By user**: the user's roles, the menus they open and the roles granting each, and for every model involved the field access (each role's setting and the access that holds) and the row reach (each role's rule and the resulting reach)
- **By menu**: every user who opens the menu and the roles they reach it through (administrators included)

Every verdict on the page is worked out by **the very code in erupt-upms that enforces it** (menus, field permissions, data permissions), so the page cannot drift from what is enforced. A tenant package's limits on menus are taken into account as well.

## Delegated Admin

By default an administrator who can open User Management and Role Management manages every user and hands out every role. **Identity & Access → Delegated Admin** narrows that per role, one row per role:

| Field | Description |
| --- | --- |
| Role | The rule applies to administrators holding this role |
| Managed Users | Own organization / own organization and below / own and managed organizations (with those below) / chosen organizations (with those below); worked out from the administrator's own organization |
| Assignable Roles | Only the roles the administrator holds (default) / chosen roles |

How it applies:

- The roles with a say are the administrator's active roles that open the user or role page; **if any of them has no row**, the administrator is not narrowed; otherwise the reach is the union of the rows
- The super administrator is never narrowed

erupt-upms enforces the reach: the user list, the organization tree and the role options are filtered; adding, moving or deleting a user beyond reach, giving or taking a role beyond reach, changing one's own roles and changing what a role opens are refused.

## How Enforcement Works

erupt-iam contains no login code of its own. At the security-sensitive moments of an account's life erupt-upms asks every `xyz.erupt.upms.spi.LoginPolicy` bean in order (`@Order`), and the first non-null refusal wins:

| Hook | Called from | Notes |
| --- | --- | --- |
| `beforeLogin` | The `/login` endpoint and erupt-sso, before the account is looked up | Login risk checks address, time window and region here |
| `beforeIssueToken` | `EruptUserService.completeLogin`, which every login path (password, MFA ticket exchange, single sign-on, passkey) goes through | May change the `LoginModel` (raise `resetPwd` for an expired password) or return a refusal |
| `validateNewPassword` | Self-service change, admin reset, new-user form, SCIM | A violation message rejects the new password |
| `afterPasswordChange` | Same, inside the change's transaction | Receives the superseded hash and salt, archived for the reuse ban |

What erupt-iam plugs in:

| Bean | Order | Extension point | Role |
| --- | --- | --- | --- |
| `PasswordPolicyEnforcer` | 100 | `LoginPolicy` | Password rules, forced change on expiry, history archive |
| `RiskPolicyEnforcer` | 200 | `LoginPolicy` | IP lists, time windows, regions, session ceiling |
| `MfaPolicyEnforcer` | 300 | `LoginPolicy` | Mandatory MFA |
| `PasskeyPolicyEnforcer` | 310 | `LoginPolicy` | Mandatory passkey |
| `SessionSettingsOverride` | — | `UpmsSettingsOverride` | Runtime overrides of the session & login settings |
| `IamRolePower` | — | `RolePower` | Each role's field and data rules |
| `IamAdminScopeProvider` | — | `UpmsAdminScope` | Delegated admin reach |

```mermaid
flowchart LR
    A[Login request] --> B{beforeLogin<br/>IP lists / time window / region}
    B -- refused --> X[Policy message]
    B -- passes --> C[Account / password / captcha / MFA<br/>erupt-upms built-in checks]
    C --> D{beforeIssueToken<br/>password expiry / session ceiling / required MFA / required passkey}
    D -- refused --> X
    D -- passes --> E((Session issued))
```

:::tip
A policy refusal is **not** a credential failure: it never counts toward the login lock and never triggers the captcha.
:::

## Working with Other Modules

- **[erupt-tenant](/en/modules/pro/erupt-tenant/)**: password history, passkeys, field / data permissions and delegated admins are tenant-scoped and follow the tenant of their user or role; users and roles created over SCIM land in the bound user's tenant. The security policy and directory sources are platform-level; added fields are the same for every tenant
- **[erupt-sso](/en/modules/erupt-sso)**: single sign-on answers to the same `LoginPolicy` beans; a policy refusal surfaces through the SSO error redirect
- **[erupt-designer](/en/modules/erupt-designer)**: the design page of added fields is the designer in extend mode

## Known Limitations

- A full sync runs inside one transaction while LDAP / HTTP network I/O happens; fine at usual directory sizes, worth watching past several thousand entries
- Reaching the session ceiling clears all of the account's older sessions, not just the oldest one
- SCIM listing filters and pages in memory, which suits admin-scale user tables
- When a platform invalidates its access token, that run fails and the next one recovers; there is no retry mid-run

# Site Settings

> 2.5.0+

**System Management → Site Settings** is a form edited at runtime: administrators change the site's brand, login page, appearance defaults, languages, navigation, links, read-only / maintenance mode and watermark without touching code or restarting. It **supplements [app.js](/en/guide/config-frontend), it does not replace it**:

- a setting **filled in** here overrides the same key of `window.eruptSiteConfig`;
- a setting left **blank** keeps the `app.js` value;
- what the form does not cover (API domain, map vendor, `r_tools`, router and lifecycle callbacks, ...) stays in `app.js` alone.

The menu is a **form** menu (code `EruptSiteSetting`, sort 60); the roles it is granted to can change the site settings. The form is filled in steps: Brand → Login Page → Appearance → Language → Navigation → Read-only Mode → Maintenance (platform only) → Watermark.

![Site Settings](/upms/site-setting.png)

## How It Takes Effect

`/erupt-api/erupt-app`, which the frontend reads at startup before login, carries a `site` patch holding only the keys an administrator filled in. The frontend lays it over `window.eruptSiteConfig` (theme keys under `theme`), resolves uploaded image paths to attachment URLs, and re-applies the title, primary color and favicon. The settings that override `erupt-app` properties (watermark, offered languages) travel under the patch's `app` key and override what `/erupt-app` returns, without rewriting the configuration.

```mermaid
flowchart LR
    A[app.js<br/>eruptSiteConfig] --> C{overlay}
    B[Site settings<br/>site patch of /erupt-app] --> C
    C --> D[Effective site config]
```

- The settings are stored in `e_upms_site_setting`, **one row per tenant**, the whole form as one JSON document in the `settings` column — a new setting never needs a schema change.
- The server caches the settings for 30 seconds: a save applies at once on the node that took it, and the other nodes of a cluster follow within 30 seconds. The time window of the login notice is evaluated on every request.
- Appearance settings are **defaults**: they apply until a user makes a choice of their own in the page settings drawer, unless [Lock Appearance](#appearance) is on.

## Brand

| Setting | app.js key | Description |
| --- | --- | --- |
| Site Title | `title` | Browser tab and login page title |
| Site Description | `desc` | Shown under the title on the login page |
| Logo Text | `logoText` | Next to the header logo; blank follows the title |
| Header Logo | `logoPath` | Uploaded image |
| Collapsed Logo | `logoFoldPath` | Shown when the sidebar is collapsed; blank follows the header logo |
| Login Logo | `loginLogoPath` | Blank follows the header logo |
| Favicon | `faviconPath` | Browser tab icon: ico / png / svg |
| App Icon | `pwa.icon` | Icon of the installed app (PWA): svg, or a png / jpg / webp of 512px or more; the frontend rebuilds the manifest so the installed app takes the site title and this icon |
| Footer Text | — | Plain text at the foot of the login page, replacing the default copyright line (a registration number fits here) |
| Copyright Line | `copyright` | Show / Hide; blank follows app.js |

## Login Page

| Setting | Description |
| --- | --- |
| Login Layout | Centered card / Form docked right / Wide card / Wallpaper / Poster, i.e. `theme.loginLayout` |
| Login Background | Replaces the stock login artwork, i.e. `theme.loginBackground` |
| Login Notice | A banner above the login form, e.g. a maintenance window; blank shows none |
| Notice From / Notice Until | An optional time window: a blank start means at once, a blank end means until removed; filtered on the server |
| Registration Page | Shows a sign-up link on the login page |
| Privacy Policy / Terms of Service | Links shown under the login form |
| Require Consent | On: users must tick their agreement to the linked documents before signing in, for the password form and single sign-on alike; applies only when at least one of the two links is set |

The registration page, privacy policy and terms accept `http(s)://` addresses or paths on this site (starting with `/`) only. The check runs on save, so nothing that runs script, such as `javascript:`, gets through.

## Appearance

| Setting | Description |
| --- | --- |
| Primary Color | Default primary color until a user picks one |
| Header Color | Blank follows the primary color |
| Skin | Default skin: Default / Classic / Workspace / Polaris / Neon / Liquid Glass / Brutalist / Terminal |
| Color Scheme | Light / Dark / Follow the system |
| Page Filter | No Filter / Grayscale / High Contrast. Applies to the whole site, login page included, and is **forced on everyone** rather than a default users can change — grayscale for a day of mourning, say |
| Form Panel | Floating dialog / Right panel / Fullscreen |
| Lock Appearance | Locked: users can no longer change colors, skin or menu mode, and their earlier choices are dropped; light/dark and compact stay theirs. Same as `theme.customizable` |
| Compact Mode | Denser spacing by default |

A user's own color assist (protan / deutan / tritan) and the "invert colors" switch, in the appearance group of the page settings drawer, compose with the site's page filter.

## Language

| Setting | Description |
| --- | --- |
| Default Language | For users who never picked one, and the fallback when a user's saved language is no longer offered |
| Offered Languages | The languages users can switch to, overriding `erupt-app.locales`; offering one hides the language switch |

The default language must be among the offered ones (checked against `erupt-app.locales` when none are chosen), otherwise the save is refused.

## Navigation

| Setting | Description |
| --- | --- |
| Default Home | Picked from the menu tree. Opened after login for users with no [home menu](/en/modules/erupt-upms/user) of their own — provided they may open it; otherwise the system home page opens |
| Menu Mode | Sidebar / Categories in the header / Two-column sidebar / Header only / Group titles / Header with second row |
| Menu Group Titles | Whether the sidebar shows section titles by module group |
| Multiple Tabs | Whether pages open as tabs by default |
| Hidden Header Tools | Multi-select: Menu Search / Notifications / Refresh / Fullscreen / Language Switch / Appearance Settings; blank shows them all |
| Links | A list of custom links, see below |

### Links

Links is a list of sub-forms for help docs, a ticket desk, a support line and the like. They show in list order and always render as plain links, never as HTML:

| Field | Description |
| --- | --- |
| Link Text | Required |
| Link URL | Required. `http(s)://`, a path on this site (starting with `/`), `mailto:` or `tel:` |
| Icon | Optional |
| Open In | **New Window** (default) / **Current Page** (leaving the app) / **Inside App** (as a page inside the app frame) |
| Show In | **Header Toolbar** (default) / **Avatar Dropdown** / **Login Page Footer** |

**Inside App** loads a page, so it takes `http(s)` and site paths only; `mailto:` / `tel:` work with the other two ways.

## Read-only Mode

| Setting | Description |
| --- | --- |
| Read-only Mode | On: **nobody can add, edit or delete records**, queries go on; for a data migration or an audit |
| Read-only Message | Shown to a user whose change was refused; blank uses the standard text "The system is in read-only mode: records cannot be added, edited or deleted for now" |

Read-only mode is `SiteReadOnlyGate`, an `EruptModifyGate` of the highest precedence: it is asked before every other write gate (approval, for one), so a change is never sent into an approval it could not be applied from. It is enforced on the server only and never delivered with `/erupt-app`. The site settings themselves are a form view, which no write gate guards, so an administrator can always come back and switch read-only mode off.

## Maintenance Mode

> Platform only

| Setting | Description |
| --- | --- |
| Maintenance Mode | On: **only administrators (the Admin switch on the user) can sign in or keep working**; everyone else is signed out at their next request and sees the message |
| Maintenance Message | Shown on the login page and to refused users; blank uses the standard text "The system is under maintenance; please try again later" |

Sign-in is refused by `MaintenanceLoginPolicy`, a [`LoginPolicy`](/en/modules/erupt-upms/user#login-policy-loginpolicy) checked before a token is minted, so every login path — password, MFA, single sign-on — passes through it. The refusal is a verdict, not a credential failure: it counts toward neither the login lock nor the captcha. Sessions already open are signed out by the security interceptor at their next request. The login page shows the maintenance message as a banner.

## Watermark

| Setting | erupt-app property | Description |
| --- | --- | --- |
| Watermark | `erupt-app.water-mark` | On / Off |
| Watermark Text | `erupt-app.water-mark-content` | Added after the user's name, e.g. Internal |
| Watermark Date | `erupt-app.water-mark-date` | Show / Hide |

These three override the configured values through the `/erupt-app` patch; blank keeps `application.yml`, see [Configuration](/en/guide/configuration).

## Multi-tenancy

With [erupt-tenant](/en/modules/pro/erupt-tenant/) each tenant has its own row of site settings. A tenant administrator opens the same Site Settings menu in a tenant session and edits the tenant's own:

- **Field-by-field overlay**: a tenant's effective settings are the platform's with the tenant's filled-in fields laid over them. A field the tenant leaves blank keeps the platform's value.
- **Links merged**: both the platform's and the tenant's links show, the platform's first.
- **Maintenance is platform only**: the maintenance section is hidden from tenants (`PlatformOnly`) and never stored in a tenant's settings; the platform's maintenance mode holds for every tenant.
- **Read-only mode**: the platform's switch holds for every tenant; a tenant may switch its own on, never the platform's off.
- **Delivered per tenant**: the frontend sends its token with the startup `/erupt-app` request, so a signed-in tenant user receives the tenant's merged settings; when the settings delivered after login differ from those before it, the page reloads once to apply them.

## Table

### e_upms_site_setting

Extends `MetaModelUpdateVo` (with `id`, `create_by`, `create_time`, `update_by`, `update_time`), unique on `tenant_id`:

| Column | Type | Description |
| --- | --- | --- |
| `tenant_id` | VARCHAR | Owner tenant, `"0"` for the platform, one row per tenant |
| `settings` | JSON | The whole form as a JSON document; the default home menu is kept by id |

Projects with JPA schema generation get the table on upgrade; projects that manage the schema by hand should create it as above.

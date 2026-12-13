---
title: "EruptSiteSettingStore × PlatformOnly × SiteReadOnlyGate: In Site Settings, Blank Is a Value Too"
description: "An admin's site settings page is usually a table: what it stores is what the site is. Erupt's site settings are a patch: 42 settings stored as one JSON document, only the filled keys delivered, laid over app.js and the platform's settings; read-only mode and maintenance mode do not rely on the frontend and hang on two existing SPIs. This issue covers the three layers and what they cost."
outline: deep
---

# Issue 31 · Blank Is a Value Too

> A site settings page is usually treated as the source of truth: what the table stores is what the site is. The site settings Erupt landed over the last two weeks go the other way. **They do not own the configuration; they are a patch**: a key the administrator left blank is not delivered at all and the `app.js` value stays, and a key a tenant left blank keeps the platform's. So the most common state of the form, "blank", has a definite meaning: **I have no say here, ask the layer below**. To make that hold, the form does not have a single `boolean`.
>
> _Published 2026-11-25 · ~9 min read_

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt WeChat Official Account" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · Official Account</div>
    <div class="topic-mp-qr__title">Follow the Erupt Official Account</div>
    <p class="topic-mp-qr__desc">Each issue debuts here, along with release notes, source-code deep dives, and community case studies.</p>
  </div>
</div>

[[toc]]

## 1. Why this issue

Changing the site title, swapping the logo, putting a notice on the login page, switching the whole site to read-only for a while: in Erupt these used to mean editing `resources/public/app.js` and redeploying. The common answer among admin frameworks in China is a settings table:

- **RuoYi / JeecgBoot and their relatives**: a parameter table in the admin, one key and value per row, with the site name, switches and the like each taking a row.
- **DingTalk Yida / Jiandaoyun**: a company's branding and appearance are configured in the admin console, on top of the platform's defaults.

We have not seen how these products are built inside and draw no conclusion about them. What we can state is the cost built into "the table is the truth": **once the table exists, who wins between it and the same key in the deployment files?** The usual outcome is that the table wins, so the table has to be complete: every key needs a row, a new setting needs seed data and a default, and with tenants that is multiplied by the number of tenants.

So the claim of this issue is:

> **Site settings should not be complete. They record only what someone explicitly changed, and everything else falls through to the layer below. Blank is a value too.**

Five commits in the main repository (`751db1b8e` → `64449060a`, 11-19 to 11-23) built this into `erupt-upms`.

:::info Version note
The source for this issue is on the `develop` branch of the main repository. **It is not in 2.4.0** and ships with the next release.
:::

## 2. Two paradigms

| | The table is the truth | Settings are a patch (Erupt) |
|---|---|---|
| A setting left unfilled | Needs a default, in the table or in code | Not delivered; the layer below applies |
| Relation to deployment files | The table overrides the file, or the two do not know each other | `app.js` is the base, settings are laid over it key by key |
| Adding a setting | A column or a row, plus a default | A field; the table is untouched |
| Type of a switch | `boolean`: on / off | Three states: on / off / no say |
| Tenants | A complete set per tenant | Each tenant stores what it changed, the rest is the platform's |
| Platform-enforced items | A separate permission or another table | The render condition already on the field doubles as the mark |

There are three layers, each overriding the one before: `app.js` → platform settings → tenant settings.

## 3. Facts you can count

- `xyz.erupt.upms.model.EruptSiteSetting`: **50 `@EruptField`s**, 8 of them section titles (`EditType.DIVIDE`), so **42 settings**;
- those 42 are **0 columns** in the database: `xyz.erupt.upms.model.EruptSiteSettingStore` has only `tenantId` and one JSON column `settings`, one row per tenant in `e_upms_site_setting`;
- **0 `boolean`s** on the form: every switch is a `String` holding `on`, `off` or nothing;
- **3 fields** belong to the platform alone (the maintenance section title, switch and message), marked by `xyz.erupt.upms.handler.PlatformOnly`;
- the cache window is **30 seconds** (`CACHE_MILLIS = 30_000`), cached per tenant;
- the test `SiteSettingTest` is 332 lines and 10 cases, the first of them named `onlyFilledKeysAreDelivered`.

## 4. The patch: only filled keys are delivered

The settings travel with `GET /erupt-api/erupt-app`, before login. `EruptUPMSController#eruptApp` gained one line, `app.setSite(eruptSiteSettingService.siteConfig())`, and the frontend's `startup.service.ts` calls `WindowModel.applySite(eruptAppProp.site)` to lay it over `window.eruptSiteConfig`.

What matters is the two small methods that render the patch (`xyz.erupt.upms.service.EruptSiteSettingService`):

```java
// a two-way choice as a boolean; blank (or anything else) leaves the key out
private static void flag(Map<String, Object> config, String key, String value, String yes, String no) {
    if (yes.equals(value)) config.put(key, true);
    else if (no.equals(value)) config.put(key, false);
}

private static void put(Map<String, Object> config, String key, EruptSiteSetting setting, Function<EruptSiteSetting, String> getter) {
    String value = getter.apply(setting);
    if (StringUtils.isNotBlank(value)) config.put(key, value.trim());
}
```

The frontend receives `true` / `false`, while storage holds `"on"` / `"off"` / blank. The state in between is "not delivered":

```java
flag(config, "copyright", setting.getCopyright(), "show", "hide");
flag(theme, "compact", setting.getCompact(), "on", "off");
```

Were `copyright` a `boolean`, saving the form would fix it to `true` or `false`, and the value written in `app.js` would stop counting from then on, even if the administrator only came to change the title. The matching assertion in the test is `assertFalse(site.containsKey("logoText"), "a blank field keeps the app.js value")`.

Storage follows the same idea. `EruptSiteSetting` is a form, not an entity; its class comment says "a new setting is a field here and nothing else — no column, no DDL". On save the whole form is serialized through Gson into one document, minus the id and audit fields; a referenced home menu is kept by id alone. Over these five commits the settings grew from 10 to 42, and the table structure changed once, in the last commit: from a column per setting to the document. It does not need to change again.

The form has no page code of its own. The menu is registered with `MetaMenu.createEruptClassMenu(EruptSiteSetting.class, manager, 60, MenuTypeEnum.FORM)`, reads and writes go through `formViewBehavior` and `formSave` of `xyz.erupt.annotation.fun.DataProxy`, and `beforeAdd` throws: this is a form over one document, not a table that takes rows.

## 5. The overlay: a tenant over the platform, field by field

With tenants, a session is served "the platform's settings, overridden one field at a time by what its tenant filled in":

```java
private static EruptSiteSetting overlay(EruptSiteSetting platform, EruptSiteSetting own) {
    if (null == own) return platform;
    EruptSiteSetting merged = new EruptSiteSetting();
    ReflectionUtils.doWithLocalFields(EruptSiteSetting.class, field -> {
        if (Modifier.isStatic(field.getModifiers())) return;
        ReflectionUtils.makeAccessible(field);
        Object base = null == platform ? null : field.get(platform);
        Object mine = field.get(own);
        if (PLATFORM_ONLY.contains(field.getName())) {
            field.set(merged, base);
        } else if (base instanceof List<?> first && mine instanceof List<?> second) {
            field.set(merged, Stream.concat(first.stream(), second.stream()).collect(Collectors.toList()));
        } else {
            field.set(merged, filled(mine) ? mine : base);
        }
    });
    return merged;
}
```

Three branches, three meanings:

1. **A platform-only field is always the platform's.** `PLATFORM_ONLY` is not a second list kept by hand; it is reflected from the annotations: every field with `@Edit(ifRender = @ExprBool(exprHandler = PlatformOnly.class))` counts. `PlatformOnly` only had to answer "do not render this field in a tenant session"; the same declaration is used in `save` to strip those keys from a tenant's document and in `overlay` to ignore a tenant's value. **Cannot see it, cannot store it, cannot override it: one declaration.**
2. **Lists add up instead of overriding.** The links (`links`) are a `List`: the platform's first, the tenant's after. The test asserts `List.of("Help", "Desk")`: the platform's help link does not vanish because a tenant added a ticket desk.
3. **Everything else: yours if filled, the platform's if not.** `filled` checks a string for non-blank and a collection for non-empty. `locales` and `hiddenTools` are `Set`s and take this branch, so a tenant's choice replaces the whole set.

What tells tenants apart? Not this code. `EruptSiteSettingStore.tenantId` carries Hibernate's `@TenantId`, which narrows every query to the session's tenant and stamps it on insert, so `read` is a query without a condition: `eruptDao.lambdaQuery(em, EruptSiteSettingStore.class).one()`.

:::tip The counter-intuitive part
"Blank means the layer below" has a side effect: **"switch off what the layer above switched on" has to be an explicit value**. That is why the whole-site color filter `pageFilter` has three options instead of two: `grayscale`, `contrast`, and `none`. The source comment reads `"none" lets a tenant lift the platform's`. Blank follows the platform; `none` is a stated no. The third state is not extra complexity; it is the one state layered configuration cannot do without.
:::

### Two switches that are not delivered

Not every setting should be left to the frontend to carry out. Read-only mode and maintenance mode are the server's business, and each hangs on an extension point that already existed; no new mechanism was built.

**Read-only mode** is the second implementation of the 3-method interface from [Issue 29](/en/topics/modify-gate-approval):

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class SiteReadOnlyGate implements EruptModifyGate {

    @Override
    public String update(EruptModel eruptModel, JsonObject data) {
        return this.refusal();
    }

    private String refusal() {
        return eruptSiteSettingService.readOnlyActive() ? eruptSiteSettingService.readOnlyMessage() : null;
    }

}
```

(The injected `EruptSiteSettingService` field is left out, as are `add` and `delete`, which return `refusal()` as well.) It is ordered first for a reason given in the class comment: "a change is not sent into an approval it could not be applied from". While the site is read-only, no approval should be opened for a change that could never be written. The `readOnly` field is not delivered with `/erupt-app`; the frontend does not know about it and does not need to. The platform's switch holds for every tenant; a tenant may switch its own on, never the platform's off.

**Maintenance mode** hangs on `xyz.erupt.upms.spi.LoginPolicy`, which also entered the main repository in these two weeks (`332dd31b6`). `MaintenanceLoginPolicy#beforeIssueToken` turns non-administrators away before a token is minted, and password, MFA and single sign-on all pass through it; sessions already open are signed out by `EruptSecurityInterceptor` at their next request, with a 401.

How does an administrator switch read-only mode off again? The site settings are a form view, saving goes through `formSave`, and no gate guards that.

## 6. How does it compare with RuoYi / JeecgBoot / Yida?

We have not tested these products item by item. The middle column lists **questions worth asking when you choose**; their official documentation is the reference.

| Dimension | Platforms in China: what to ask | Erupt |
|---|---|---|
| Settings and deployment files | RuoYi's parameter settings, JeecgBoot: who wins between a value in the table and the same key in a config file? Where does an unset key fall back to? | `app.js` is the base; only filled keys are overridden |
| Adding a setting | Does it take a column or seed data? How does an environment with schema generation off upgrade? | A field; storage is one JSON document, no DDL |
| An "unset" switch | Two states or three? Does saving the form pin switches nobody touched? | `on` / `off` / blank, and blank is not delivered |
| Platform and tenant | Yida, Jiandaoyun: how are a company's branding settings merged with the platform's defaults, as a whole or per field? | Per field; links add up; 3 fields belong to the platform alone |
| Read-only / maintenance | Does the frontend hide buttons, or does the server refuse writes? What about requests that skip the UI? | `EruptModifyGate` and `LoginPolicy` refuse on the server |
| Multiple instances | How long until a change holds? Broadcast, polling or restart? | At once on this node, within 30 seconds on the others |

### Costs and limits

- **Not released yet**, see the note at the top.
- **A patch cannot empty a value.** If `app.js` sets a footer text, the settings page cannot make it blank: blank means fall through. Only items that reserve an explicit `none`, like `pageFilter`, can be cancelled.
- **Other nodes lag by up to 30 seconds.** A save evicts the cache on this node only and nothing is broadcast; maintenance mode and read-only mode sit inside that window too.
- **Read-only mode guards three entry points.** It is an `EruptModifyGate`, and the gates are asked only in `EruptModifyController` on add, update and delete; the paths Issue 29 listed as bypassing the gate, such as import and cell edit, bypass it under read-only mode as well.
- **A JSON document has no column constraints.** Types and allowed values are held by the form's annotations and `EruptSiteSettingDataProxy#check` (the default language must be among the offered ones; links accept `http(s)`, a path on this site, and `mailto:` / `tel:`); a value written straight into the database is checked by nobody.
- **`app.js` does not go away.** The map vendor, the domain, route callbacks and more are not on this form. The class comment is direct: "A supplement to app.js, not a replacement".

## 7. Up and running in 5 minutes

The full path from an empty project to a working admin page is its own page:

**→ [Quick Start](/guide/quick-start)**

Site settings come with `erupt-upms`; there is no extra dependency or yaml. Once the release is out, sign in as an administrator and the "Site Settings" form is in the menu: fill in what you want to change and leave the rest blank. To see what was delivered, read the `site` field of the `GET /erupt-api/erupt-app` response; keys left blank are not in it. What each `app.js` key means is in [Frontend config (app.js)](/en/guide/config-frontend).

To add a switch of your own, such as a site-wide freeze, implement `xyz.erupt.core.service.EruptModifyGate` as in §5 and register it as a Spring bean.

## 8. Next issue

First, a debt: "batch edit" has been announced here as the next issue several times running and has not been delivered. We stop giving it a date. It stays in the pool, and the issue that covers it will simply be that issue.

The next issue more likely continues with the other half of this one. The `LoginPolicy` that maintenance mode uses has 4 methods, and right after it came `xyz.erupt.upms.spi.UpmsSettingsOverride`: 7 methods that return `null` by default, letting the session lifetime, the login lock, the captcha threshold and the MFA switch be overridden at runtime. **Once more, "returning null means the configuration file decides."** Why policies on the login path should not be written into `LoginProxy` is next.

---

:::info Join the discussion
Source covered in this issue: in the main repository `erupt-upms/.../upms/model/EruptSiteSetting.java`, `.../upms/model/EruptSiteSettingStore.java`, `.../upms/model/EruptSiteLink.java`, `.../upms/model/data_proxy/EruptSiteSettingDataProxy.java`, `.../upms/service/EruptSiteSettingService.java`, `.../upms/service/SiteReadOnlyGate.java`, `.../upms/service/MaintenanceLoginPolicy.java`, `.../upms/handler/PlatformOnly.java`, `.../upms/spi/LoginPolicy.java`, and `erupt-test/.../upms/SiteSettingTest.java`.

Under patch semantics, how should "empty this value" be expressed: an explicit "none" per field, or one shared "reset to blank" marker? Leave a note in [GitHub Discussions](https://github.com/erupts/erupt/discussions).
:::

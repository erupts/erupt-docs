# Frontend Configuration (`app.js`)

:::info Configuration is split into four pages
Erupt is configured in two places: the **backend** in `application.yml`, and the **frontend** through static files under `resources/public/`. Every entry is optional; configure only what you need.

- [Backend configuration (`application.yml`)](/en/guide/configuration): `erupt-app`, `erupt`, `erupt.upms`, `erupt.redis-session`, `erupt.telemetry`
- [Frontend configuration (`app.js`)](/en/guide/config-frontend): site info, logos, appearance defaults, PWA, router and lifecycle hooks
- [Frontend styles (`app.css`)](/en/guide/config-style): override or extend the UI styles
- [Custom home page (`home.html`)](/en/guide/config-home): replace the welcome page shown after login
:::

## Recommended: adjust it visually in Site Settings

> 2.5.0+

The common items — title, logos, login page, appearance, languages, navigation, watermark — are **best changed visually under System Management → [Site Settings](/en/modules/erupt-upms/site-setting)**: what you see is what you get, and a save takes effect at once, with no file edit, no rebuild and no restart.

1. Sign in as an administrator and open **System Management → Site Settings**;
2. Go through the sections (Brand → Login Page → Appearance → Language → Navigation → Read-only Mode → Maintenance → Watermark) and fill in only what you want to change; leave the rest blank;
3. Click **Save** and refresh the page to see the result (other nodes of a cluster follow within 30 seconds).

### Brand

Site title, description, logo text, the header / collapsed / login logos, the favicon and the PWA app icon — just upload the pictures.

![Site Settings - Brand](/upms/site-setting.png)

### Login page

Login layout, background picture, a login notice (with an optional time window), the registration page and the privacy policy / terms of service links.

![Site Settings - Login Page](/upms/site-setting-login.png)

### Appearance

Primary color, header color, skin, color scheme, page filter, how forms open and compact mode; turn on Lock Appearance to give everyone the same look.

![Site Settings - Appearance](/upms/site-setting-appearance.png)

### Navigation

Default home page, menu mode, menu group titles, multiple tabs, hidden header tools, and custom links in the header, the avatar menu or at the bottom of the login page.

![Site Settings - Navigation](/upms/site-setting-navigation.png)

Every item is described in [Site Settings](/en/modules/erupt-upms/site-setting).

### What goes where

| To change | Site Settings section | app.js key |
| --- | --- | --- |
| Title, description, logo text | Brand | `title`, `desc`, `logoText` |
| Header / collapsed / login logo, favicon, PWA icon | Brand | `logoPath`, `logoFoldPath`, `loginLogoPath`, `faviconPath`, `pwa.icon` |
| Show / hide the copyright line, footer text | Brand | `copyright` |
| Login layout, background picture, registration page | Login Page | `theme.loginLayout`, `theme.loginBackground`, `registerPage` |
| Primary color, header color, skin, dark mode, compact, form panel, lock appearance | Appearance | `theme.primaryColor`, `headerColor`, `skin`, `dark`, `compact`, `formPanelMode`, `customizable` |
| Menu mode, menu group titles, multiple tabs | Navigation | `theme.menuMode`, `theme.menuGroups`, `tabReuse` |
| Default language, available languages, watermark | Language / Watermark | — (overrides `erupt-app.*` in `application.yml`) |

**Precedence**: a value filled in Site Settings overrides the same key in `app.js`; a blank one keeps the `app.js` value.

## What still needs app.js

Site Settings does not cover the API domain, the map, or anything that is a function (custom buttons, callbacks); those stay in `app.js`. Create the file manually at `/resources/public/app.js`. A project that needs none of the items below can do without the file.

```javascript
window.eruptSiteConfig = {
    // Erupt API endpoint — required for frontend/backend separation
    domain: "",
    // Attachment URL. Since 2.3.0 an empty value is filled from the AttachmentProxy registered on the backend (e.g. erupt-data-s3); set it only as an explicit override
    fileDomain: "",
    // Custom copyright content (v1.12.8+)
    copyrightTxt: function() {
      return "Copyright xxxx"
    },
    // Map vendor for EditType.MAP fields and the map view, v2.4.0+
    // provider: "amap" (AMap) | "baidu" | "tencent" | "tianditu" | "google" | "osm" (OpenStreetMap, no key)
    // The vendor SDK is fetched from its CDN at runtime; nothing is bundled
    map: {
        provider: "amap",
        key: "xxxx",                       // vendor key; osm needs none
        securityJsCode: "xxxxx",           // amap only: the web security code paired with the key
        // mapId: "DEMO_MAP_ID",           // google only: the map ID advanced markers require
        // darkStyleId: "",                // baidu / tencent: a custom style id from the vendor console, used in dark mode
        // tileUrl: "",                    // osm only: an XYZ tile url template replacing OpenStreetMap's
        // center: {lng: 116.4, lat: 39.9}, // where an empty map opens; each vendor has its own default
    },
    // Legacy: the top-level amapKey / amapSecurityJsCode still configure the amap vendor; keys set inside map win
    // amapKey: "xxxx",
    // amapSecurityJsCode: "xxxxx",
    // The PWA icon's right-click menu, v2.3.0+ (the icon itself is uploaded in Site Settings)
    pwa: {
        // shortcuts: [{name: "Home", url: "./#/"}], // hash routes work; optional icon / description
    },
    theme: {
        // workspace skin only: navigation frame preset, derived from primaryColor when unset (v2.3.0+)
        //   light: "mist" | "sky" | "azure" | "salt" | "gray" | "mint" | "mint-chip" | "lime" | "citrus" | "banana" | "brass" | "almond" | "peach"
        //          | "dawn" | "blush" | "raspberry" | "mauve" | "lilac" | "lavender-mint"
        //   dark:  "deep-sea" | "lagoon" | "indigo" | "slate" | "starry" | "teal" | "jade" | "pine" | "clementine" | "wine" | "aubergine" | "plum" | "graphite"
        // workspaceFrame: "sky",
    },
    // Custom items shown in the user-avatar menu (v1.12.21+); plain links can go in Site Settings → Navigation → Links
    userTools: [{
        text: "Custom user tool",
        icon: "fa fa-snowflake-o",
        click: function (event) {
            alert("On Click")
        }
    }],
    // Custom buttons in the top-right navigation bar; plain links can go in Site Settings → Navigation → Links
    r_tools: [{
        icon: "fa-eercast",
        render: () => {
          return `<h2>Custom render</h2>`
        },
        mobileHidden: false,
        click: function (event) {
            alert("Function button");
        }
    }],
};

// Route callbacks
window.eruptRouterEvent = {
    demo: {
        load: function (e) { },
        unload: function (e) { }
    },
    $: {
        load: function (e) { },
        unload: function (e) { }
    }
};

// Erupt lifecycle hooks
window.eruptEvent = {
    startup: function () { },
    login: function(user){
      window.notify.success("Tip", "login success")
    },
    logout: function(user){ }
}
```

## Defaults in app.js (optional)

The items Site Settings can change may also be written into `app.js`, as defaults shipped with the code — say, to keep several environments alike or to put the configuration under version control. A blank item in Site Settings takes the value from here; a filled one wins.

```javascript
window.eruptSiteConfig = {
    // Title
    title: "Erupt",
    // Description
    desc: "Universal data management framework",
    // Whether to display copyright info
    copyright: true,
    // Enable multi-tab route reuse by default (v2.2.0+); the user's choice in the settings drawer wins
    tabReuse: false,
    // Logos: leave a key out to use the default (the bundled erupt mark); set it to null or '' to show nothing in that slot. All three keys follow this rule since v2.3.0
    // logoPath: "erupt.svg",      // expanded header logo (default: the bundled erupt mark)
    // logoFoldPath: null,         // logo once the sidebar is collapsed, v1.12.21+ (default: follows logoPath; with no logo at all the site's initial is drawn in a framed square)
    // loginLogoPath: null,        // login page logo (default: follows logoPath)
    // Logo text
    logoText: "erupt",
    // Registration page URL
    registerPage: "",
    // Browser tab icon — ico, png or svg; defaults to favicon.ico (v2.3.0+)
    // faviconPath: "https://docs.erupt.xyz/icon.svg",
    // Installed app (PWA), v2.3.0+. Name, description and color come from logoText / title / desc and the header
    pwa: {
        // icon: "assets/pwa-icon.svg",             // svg, or a png / jpg / webp of 512px or larger
    },
    // Appearance defaults. Each one applies only until the user picks something in the
    // "Page config" drawer; that choice is remembered in the browser and wins from then on
    theme: {
        // Let users change the branding side of the appearance (theme color, header color, skin, navigation color, menu mode), v2.3.0+
        // false hides those controls, purges choices users saved earlier and forces what is configured here; light/dark and compact stay per-user
        customizable: true,
        // Primary color; the default is rgb(22, 119, 255) as of 2.2.0
        primaryColor: "rgb(22, 119, 255)",
        // Header bar color: "primary" (follow the primary color) or any CSS color
        headerColor: "primary",
        // Color scheme: false | true | "auto" (follow the OS)
        dark: false,
        // Compact mode
        compact: false,
        // Skin: "default" | "brutalist" | "liquid-glass"
        //   | "workspace" (chat-app frame: brand-tinted sidebar + header, content as a rounded card, v2.3.0+) | "classic" (Ant Design Pro: navy sidebar, white header, v2.3.0+)
        //   | "terminal" (phosphor console: black canvas, monospace, one glowing accent, v2.4.0+; dark only as of 2.5.0)
        //   | "polaris" (Shopify admin: near-black bar, gray workbench, ink beveled buttons, v2.5.0+) | "neon" (sci-fi console: deep-space chrome, glass panels, neon glow, dark only, v2.5.0+)
        //   "material" was removed in 2.5.0; that value shows the default skin
        skin: "default",
        // Menu mode: "normal" sidebar | "group" categories as flat group titles (v2.3.0+) | "dual" two-column sidebar | "split" categories in the header
        //   | "top" whole menu in the header, no sidebar | "top-split" categories in the header, their children in a second row, no sidebar (v2.3.0+)
        menuMode: "normal",
        // Section titles by module group in the sidebar (business / AI / developer tools / operations / data sources); false hides them, v2.4.0+
        menuGroups: true,
        // How record forms open: "center" floating dialog | "side" right panel | "full" fullscreen (v2.3.0+)
        // formPanelMode: "center",
        // Login page layout: "center" card on the artwork | "cover" form docked right | "wide" one wide card, brand left | "wallpaper" full-screen picture, frosted card | "poster" headline brand, small card (v2.3.0+)
        // loginLayout: "center",
        // Login page picture; replaces the stock artwork in every layout ("wallpaper" adds the frosted card) (v2.3.0+)
        // loginBackground: "https://example.com/login-bg.jpg",
    },
};
```

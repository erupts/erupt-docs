# UI & Interaction

Erupt's screens are generated from annotations, but **how comfortable they are to use** is not. Everything below ships enabled, needs no configuration, and is mostly remembered per user and per model in the browser — reopen a page and it looks the way you left it.

## Appearance Settings

The ⚙️ button in the top-right opens the **Page config** drawer; every change applies immediately:

![Page config](/ui/page-config.png)

### Appearance

| Setting | What it does |
| --- | --- |
| Theme color | 18 presets plus a color picker, and a reset back to the default `rgb(22, 119, 255)`. Brutalist and Terminal bring palettes of their own (pastels / phosphors), each remembered separately, and switching skins swaps the palette in <Badge type="tip" text="v2.4.0+" />; Polaris (ink) and Neon (neon) likewise keep palettes and storage slots of their own <Badge type="tip" text="v2.5.0+" /> |
| Header color | Follow the theme / follow the theme color / a preset / a custom color; the Brutalist, Terminal and Neon skins own their top bar, so the picker is not offered there |
| Color scheme | Light / Dark / System (System follows the OS live). Neon and Terminal exist only in the dark: while one is on the page stays dark and the settings drawer, header, login page and lock screen hide the light / dark switch; the saved choice is left alone and returns with any other skin <Badge type="tip" text="v2.5.0+" /> |
| Compact mode | Tightens spacing to fit more on screen; combines with dark |
| Skin | Default / Classic / Workspace / Polaris / Neon / Liquid Glass / Brutalist / Terminal — mutually exclusive; since 2.3.0 the picker is a tile grid with a miniature of each shell <Badge type="tip" text="v2.3.0+" /> |
| Navigation color | Workspace skin only: 32 light / dark frame presets <Badge type="tip" text="v2.3.0+" /> |

Besides the default skin, two arrived earlier:

- **Brutalist**: neo-brutalism — a warm off-white canvas, thick black outlines, hard offset shadows, square corners and candy color blocks, redrawn in the raft.build style since 2.3.0; it brings its own pastel palette, remembered separately, and its header is part of the skin
- **Liquid Glass**: the sidebar is a translucent glass panel with background blur and a highlighted edge, floating over an ambient color field

Two skins are new in 2.3.0 <Badge type="tip" text="v2.3.0+" />:

- **Workspace**: a Slack / Feishu / DingTalk style shell — header and sidebar share one brand-tinted frame and the content floats on it as a rounded card. The frame comes in 32 light / dark presets (a light frame flips the navigation text to ink); the site default is `theme.workspaceFrame`, and when unset the frame is derived from the primary color. The login page wears the same frame under this skin
- **Classic**: the Ant Design Pro shell — navy sidebar beside a white header; in the top-menu modes the navy moves into the header

New in 2.4.0 <Badge type="tip" text="v2.4.0+" />:

- **Terminal**: a phosphor console — black canvas, monospace type, square corners, no shadows, surfaces divided by dashed rules. The whole shell uses one color, the theme color, and the skin brings its own CRT phosphor palette (P1 green by default, plus amber, cyan, magenta, white and more) kept in a storage slot of its own so it never leaks into the other skins; the header color picker is hidden under this skin. As of 2.5.0 Terminal exists only in the dark; there is no light variant any more <Badge type="tip" text="v2.5.0+" />

The skins:

| Classic | Workspace |
| --- | --- |
| ![Classic skin](/ui/skin-classic.png) | ![Workspace skin](/ui/skin-workspace.png) |

| Brutalist | Liquid Glass |
| --- | --- |
| ![Brutalist skin](/ui/skin-brutalist.png) | ![Liquid Glass skin](/ui/skin-liquid-glass.png) |

Terminal:

![Terminal skin](/ui/skin-terminal.png)

`theme.customizable: false` in `app.js` <Badge type="tip" text="v2.3.0+" /> hides the branding controls — theme color, header color, skin, navigation color and menu mode — in the settings drawer, the sidebar, the login page and the home page alike, purges choices users saved earlier and forces the configured menu mode, so everyone sees one appearance. Light / dark and compact are personal comfort settings and stay switchable.

### Skins Added and Removed <Badge type="tip" text="v2.5.0+" />

Two new skins:

- **Polaris**: the Shopify admin shell — a near-black bar whose color shows through the rounded top corners of a gray menu column and the page; a white chip marks the current menu row, the primary button is beveled ink, and 8px controls sit on 12px surfaces. It keeps a theme color slot of its own, ink `#303030` by default, with ink plus the regular presets as its palette; the login page is restyled too
- **Neon**: a sci-fi console — deep-space chrome with a nebula, glass panels, a neon glow on the current menu row and on focus. Dark only; it brings its own neon palette (electric violet `#7c5cff` by default, plus electric blue, cyan, teal, hot pink, amber, purple and indigo), remembered separately; its header is part of the skin, so no header color is offered

| Polaris | Neon |
| --- | --- |
| ![Polaris skin](/ui/skin-polaris.png) | ![Neon skin](/ui/skin-neon.png) |

The **Material** skin (added in 2.4.0) is removed. A browser that had chosen it falls back to the default skin, and so does a site whose `app.js` still says `theme.skin: "material"` — change it to another skin value.

### Navigation

| Setting | What it does |
| --- | --- |
| Menu mode | Single-column / Grouped (top-level categories as flat group titles) / Dual-column (icon rail plus a submenu column) / Category (top-level categories in the header) / Top (the whole menu in the header, no sidebar, content spans the full width) / Two-row top (categories in the header, their children in a second row, no sidebar). Grouped and Two-row top are new in 2.3.0, and this drawer is now the one place to switch modes <Badge type="tip" text="v2.3.0+" /> |
| Show labels when collapsed | Menu names under the icons once the sidebar is collapsed |
| Show labels on the rail | Whether the icon rail of the dual-column mode shows menu names; only offered in that mode <Badge type="tip" text="v2.3.0+" /> |
| Multiple tabs | Pages are reused as tabs so you can jump back between menus |
| Breadcrumb nav | The path bar at the top (turned off automatically in the category and top menu modes) |
| Menu section titles | Section titles by module group in the sidebar (business / AI / developer tools / operations / data sources), see [Resizable Layout](#resizable-layout); off joins the sections into one list. The site default is `theme.menuGroups` <Badge type="tip" text="v2.4.0+" /> |

### Table

| Setting | What it does |
| --- | --- |
| Table bordered | Whether cell borders are drawn |
| Table density | Compact / Middle / Large; as of 2.5.0 also switched from the table toolbar, see [Row height and density](#row-height-and-density) |
| Detail panel style | Centered dialog / Side panel / Fullscreen — see [Form Panel](#form-panel); replaces the former "Drawer for Details" switch <Badge type="tip" text="v2.3.0+" /> |
| Click row to view details | When on, clicking a table row opens that record's detail panel; off by default <Badge type="tip" text="v2.3.0+" /> |

### Others

Color-weak mode, grayscale mode, RTL layout, and a button to clear the local cache.

:::tip Defaults vs. personal choice
`theme` (`primaryColor`, `headerColor`, `dark`, `compact`, `skin`, `workspaceFrame`, `menuMode`, `menuGroups`, `formPanelMode`, `loginLayout`) and `tabReuse` in `app.js` are the **system defaults** — see [Frontend Configuration](/en/guide/config-frontend). What a user picks in this drawer is stored in their browser's localStorage and wins. Clearing the cache returns them to the defaults; with `theme.customizable: false` the branding items stop accepting user choices at all.
:::

## Login Page Layouts <Badge type="tip" text="v2.3.0+" />

The login page offers five layouts, switchable from the nav at the top of the page (the choice is saved in localStorage as `login-layout`; the switch is hidden when `theme.customizable` is `false`). The site default is `theme.loginLayout` in `app.js`:

| Layout | Value | What it looks like |
| --- | --- | --- |
| Centered card | `center` | The card floats on the artwork (default) |
| Side panel | `cover` | Full-bleed artwork, the form docked right as a 440px panel |
| Wide card | `wide` | One 800px card: brand pane on the left (logo top, title bottom), form on the right |
| Wallpaper | `wallpaper` | The picture full screen, a frosted card in the middle |
| Poster | `poster` | The brand as a poster-sized headline, a small card bottom right |


The `center` and `cover` layouts, both with a custom `theme.loginBackground` picture:

![Login page: center](/ui/login-center.png)

![Login page: cover](/ui/login-cover.png)

- Below 992px every layout collapses to the centered card
- `theme.loginBackground` swaps the stock artwork for your own picture in every layout (a vignette keeps brand and copyright legible); a URL that fails to load falls back to the stock artwork instead of a blank page
- Under the Workspace skin the login page wears the same frame colors as the shell
- With [erupt-sso](/en/modules/erupt-sso) installed, single sign-on buttons appear on the card: up to three providers share a row with their names, more become round icon buttons with a tooltip

## Resizable Layout

![Resizing the sidebar](/ui/sidebar-resize.png)

| Area | Range | Remembered |
| --- | --- | --- |
| Sidebar menu | 150px – 400px | Globally — long menu names fit in one go |
| Tree panel beside a table | 120px – 600px | **Per model**, and collapsible entirely |
| AI assistant panel | Drag to size | Open state and width, per model |

The sidebar footer carries a small toolbar: refresh the menu, **locate current menu** (expands and scrolls to the item you are on), **recently visited** (the same list the home page shows) and an in-place **keyword filter** of the tree <Badge type="tip" text="v2.3.0+" />. Since 2.3.0 the whole tree can no longer be reordered by drag (the menu follows the server order; favorites still drag), and the menu-mode switch has moved into the settings drawer. The search box at the top **searches menus**, showing matches with their full path — press Enter to jump straight there.

### Command Palette <Badge type="tip" text="v2.5.0+" />

The header search is now a command palette: one keyboard-driven list of **menus** (matched by name or route, with their parent path), **open tabs**, **recent visits**, **favorites** and **commands**; `↑` / `↓` to pick, Enter to open.

- A leading `>` lists commands only: refresh, full screen, light / dark (not offered under a dark-only skin), page settings, lock screen (not in a tenant session) and log out
- Queries that led to a pick are kept as a **search history** (up to 8, in the browser) and shown as tags while the box is empty

### Menu Section Titles <Badge type="tip" text="v2.4.0+" />

The sidebar titles its sections by **module group**: the root menus are cut into sections in their sort order, a run of root menus from one module group becomes a section, and the section is headed by the group's name — **Business** (reports, workflow, notices, printing, files…), **AI**, **Developer tools**, **Operations**, **Data sources**. Platform modules (users, permissions, security, templates) and the menus you create yourself carry no title; one of yours sorted inside a group's run stays in that section. Sort remains the only order there is: an admin moves a whole section, or a menu into one, by changing sort.

The group comes from the `ModuleGroup` each module declares when it registers; the installed modules are listed under the same groups on the new **Module center** page under System, see [Menu Management](/en/modules/erupt-upms/menu). To drop the titles, switch off "Menu section titles" in the settings drawer, or set `theme.menuGroups: false` in `app.js` as the site default.

In the category / dual-column / two-row top modes, expanding a submenu of another category no longer jumps the selection back to the current route's category.

## Table Capabilities

![Table column control](/ui/table-columns.png)

### Column control

The ▦ button in the toolbar opens the column panel:

- **Visibility**: a checkbox per column
- **Order**: drag the handle on the left to reorder
- **Pinning**: the pin button cycles through pin-left → pin-right → unpinned
- **Width**: drag the header divider; "Reset widths" at the bottom of the panel restores the defaults

All of it is saved locally **per model**, so pages never interfere with each other.

### Toolbar

| Action | What it does |
| --- | --- |
| Refresh / auto refresh | Refresh manually, or every 10s / 30s / 1min / 5min — the button lights up while it is on |
| Row height | Three densities — compact / medium / relaxed — remembered per model; a model never set follows "Table density" in the settings drawer, see [Row height and density](#row-height-and-density) <Badge type="tip" text="v2.5.0+" /> |
| Fullscreen | Expand the table area to the full screen |
| Query | Show or hide the search area; conditions and operators are remembered per model |
| Sort | Multi-field sort configuration |
| Batch edit | Appears once several rows are selected: pick a field and a value, written to every selected row — see [Batch Edit](#batch-edit) <Badge type="tip" text="v2.4.0+" /> |
| Print / Print layout | With one row selected, print that record (built-in layout or a template); "Print layout" manages the model's print templates. Shown only to users who may read a record's details, see [Print Settings](#print-settings) |
| Import / Export | Excel import and template download (subject to `@Power`); the export button writes Excel and the dropdown beside it offers the other server formats, see [Export Formats and Totals](#export-formats-and-totals) <Badge type="tip" text="v2.4.0+" /> |
| Duplicate row | Copy the selected row into a new-record form with the primary key cleared — handy for near-identical entries |
| Reset | Clear the search conditions and start over |
| AI | Opens the AI assistant panel on the right, scoped to the current model |

### Search and views

- **Switchable operators**: every search field carries an operator dropdown (equals / like / greater than / between / multi-select …), remembered per model; the server can pin one with [@Search(lockOperator)](/en/annotation/search)
- **Multiple views**: besides the table, a model can offer a [board](/en/annotation/vis-board), [calendar](/en/annotation/vis-calendar), [card](/en/annotation/vis-card) or [gantt](/en/annotation/vis-gantt) view, switched at the top and remembered per model
- **Tree-driven filtering**: with [@LinkTree](/en/annotation/link-tree) a tree appears on the left; picking a node filters the table, and the panel can be resized or collapsed

### Page State in the URL <Badge type="tip" text="v2.5.0+" />

What decides the rows on a model page used to live in memory or in the browser's storage, so a shared link or a reload could open something else. The URL now names it, and copying the address hands over exactly what is on screen:

| Parameter | Meaning |
| --- | --- |
| `?vis=` | The view on screen (`_table` for the plain table) |
| `?q=` | The search form: value, range bounds and operator per field |
| `?node=` | The node picked in the link tree |
| `?scope=` | The picks of the scopes the model declares |

A scope in a link goes through the same server check as a pick made by hand; one the user may not make is dropped and the URL is brought back in line. Only the routed page owns the URL: a drill-down or a reference dialog leaves it alone. Switching views also drops the rows of the view being left (a board or a calendar holds up to a thousand), so the table no longer lays them all out before its own page arrives.

### Row Height and Density <Badge type="tip" text="v2.5.0+" />

Every row of a table keeps one height. The row-height button in the toolbar offers three densities, and the pick is **remembered per model** in the browser; "Table density" in the settings drawer is the default of every model. The height holds for the table and the [SHEET view](/en/annotation/vis-sheet); cards, boards, matrices and the other views do not follow it:

| Density | Each cell shows |
| --- | --- |
| Compact (default) | 1 line of text |
| Medium | 2 lines of text |
| Relaxed | 4 lines of text |

A picture is as tall as those lines; what does not fit ends in an ellipsis, and resting the pointer on a cut cell shows all of it in a floating card whose text can be scrolled and selected. A cell that shows all of its text shows no card; a table with `@Layout(tableTruncate = false)` still wraps and keeps all of its text.

### Cell rendering

Cells render according to [@View(type)](/en/annotation/view), and several are interactive: images zoom on click, attachments open in a preview dialog with download, plus QR codes, progress bars, color swatches, Markdown / HTML and tags for booleans and choices. Long text is truncated with the full value on hover.

Since 2.3.0 <Badge type="tip" text="v2.3.0+" />:

- **Avatar column**: `@View(type = ViewType.AVATAR)` renders a round 32px thumbnail (120px in the detail view) with a silhouette placeholder when empty — the user table shows avatars this way
- **Wrapping cells**: with [@Layout(tableTruncate = false)](/en/annotation/layout#tabletruncate-wrapping-cells) overflowing cells wrap instead of ending in an ellipsis, and a crowded operation column keeps every action visible
- **Null booleans**: a boolean cell holding null is left blank instead of drawing an empty tag

### Bitable-style Editing <Badge type="tip" text="v2.2.0+" />

Double-click a cell (or its edit icon) to change one field in place, without opening the row form — editing data the way a spreadsheet lets you.

![Cell editing](/ui/cell-edit.png)

- **The same control the form uses**: the popover hosts the row form's own edit component, so value conversion, validation and reference pickers behave identically — copy button, AI writing assistant and character count included
- **Validated as a whole row**: the server patches the stored row with the new value and validates all of it, so a cross-field rule cannot be broken one cell at a time; `DataProxy` and the operate log match a form submission
- **Two switches**: `@Power(cellEdit)` on the model and `@Edit(cellEdit)` on the field — accounts, role codes, secrets and the like are opted out by the framework already

See [@Power → cellEdit](/en/annotation/power#celledit-in-table-cell-editing) for details.

### Batch Edit <Badge type="tip" text="v2.4.0+" />

Select several rows and a **Batch edit** button appears in the toolbar: pick one field in the dialog, enter a value, and on confirm that field is set to the same value on every selected row.

- **The same control**: the editor is the row form's own component for that field, so dates, choices, reference pickers and value conversion behave as in the form; it opens empty, and the value you enter replaces whatever each row holds
- **Which fields**: the cell-edit rules — fields visible and editable in the form that are not opted out with `@Edit(cellEdit = false)`; dividers, buttons, sub-tables, multi-forms, tab trees and other layout or collection types are not listed, nor are reference pickers that depend on another field
- **Validated per row**: the write goes through the batch cell endpoint, so each row passes the same validation, `DataProxy` and operate log as a cell edit; rows whose row-level `__power__` withdrew editing are skipped, and when none may be edited you are told so
- **Switch**: on whenever the model is editable, withdrawn with `@Power(batchEdit = false)` — see [@Power → batchEdit](/en/annotation/power#batchedit-batch-editing)

### Export Formats and Totals <Badge type="tip" text="v2.4.0+" />

- **Export formats**: the export button writes Excel; the `…` dropdown beside it lists every format the server registers — Excel, CSV, JSON, JSON Lines, Markdown — one entry each, and with rows selected only those rows are exported. The import template is always Excel (it carries the validations and hints). To customize the exported content see [DataProxy → excelExport](/en/advanced/data-proxy-excel)
- **Totals bar**: when the model has [@View(statistic)](/en/annotation/view) columns, a totals bar appears under the table with one "column · total" chip per column. The totals are computed on the server for the current query and arrive on a request of their own, so the rows never wait or re-render for them

### In-row interaction

- **Drag sort**: with [@DragSort](/en/annotation/drag-sort) configured, a grip appears at the start of each row — drag to reorder and the new order is saved
- **Row actions**: view, edit, delete, and any custom [@RowOperation](/en/annotation/row-operation) buttons
- **Remembered paging**: page size and the active view (table / card / gantt …) are kept per model; as of 2.5.0 the active view is also in the URL as `?vis=`, see [Page state in the URL](#page-state-in-the-url)

::: details What each model remembers locally
Stored in the browser's localStorage under the key `erupt.<model name>`:

| Field | Meaning |
| --- | --- |
| `columns` | Per-column visibility, width and pinning |
| `columnOrder` | Column order |
| `treeWidth` / `treeCollapsed` | Tree panel width and collapsed state |
| `aiPanelOpen` / `aiPanelWidth` | AI panel state and width |
| `searchCollapsed` / `searchFieldsCollapsed` / `searchOperators` | Search area state and the operator chosen per field |
| `pageSize` | Rows per page |
| `visIndex` | The active view |

This lives only in that browser: nothing is uploaded to the server and no other user is affected.
:::

## Dialogs & Forms

![Draggable dialog](/ui/draggable-modal.png)

- **Dialogs are draggable**: add / edit, reference pickers, sub-tables, attachment pickers — every dialog moves by its title bar, so you can push it aside and read the table underneath while filling it in
- **[Step forms](/en/annotation/form-steps)**: long forms split into a wizard at each DIVIDE
- **Input helpers**: copy the current value from the left of the input, draft it with the [AI writing assistant](/en/modules/erupt-ai/writing-assistant) on the right, and watch the live character count below
- **Code and rich text**: the code editor, Markdown and rich-text fields all support fullscreen editing and copying
- **Attachments**: multi-attachment fields reorder by drag

### Form Panel <Badge type="tip" text="v2.3.0+" />

Add / edit / view forms for a record share one **form panel** that comes in three modes. Switch from the panel's title bar or the "Detail panel style" setting in the drawer; the loaded form and any unsaved input survive the switch:

| Mode | Value | Notes |
| --- | --- | --- |
| Centered dialog | `center` | A floating, draggable dialog (default) |
| Side panel | `side` | Docked on the right; drag the edge to size it and the width is remembered (full-line forms remember their own). In view mode clicks still reach the list, and the panel is recycled for the next record |
| Fullscreen | `full` | Fills the window — for long forms and forms with sub-tables |

The site default is `theme.formPanelMode` in `app.js`; the user's own choice is stored in the browser and wins.

The title bar gathers the actions on the current record:

- **Previous / next**: step through the list with an "n / total" readout, paging automatically at the edges
- **View ↔ edit**: switch in place instead of closing and reopening
- **Copy link**: copies a deep link with `?id=<pk>`; opening the table route with it pops up that record's panel (also when tab reuse reattaches an already open tab)
- **Delete**: after a popconfirm, removes the record and moves the panel to its neighbour or closes it
- **AI assistant**: opens the chat primed with the module context and the record's current values (needs [erupt-ai](/en/modules/erupt-ai/))
- **History**: every change of the record in a drawer, with rollback (needs [erupt-revision](/en/modules/erupt-revision) and a model that has not set `@Power(revision = false)`; table rows carry no such entry) <Badge type="tip" text="v2.4.0+" />
- **More**: print (needs [erupt-print](/en/modules/erupt-print), a model that has not set `@Power(print = false)`, and the `edit` or `viewDetails` permission), see [Print Settings](#print-settings) below
- **Comments**: the record's comment stream (needs [erupt-comment](/en/modules/erupt-comment))

Closing the panel, stepping to another record or leaving edit mode asks before discarding unsaved changes. **Click row to view details** is off by default — a whole row is a large target that also carries links, buttons and editable cells. Turn it on in the settings drawer and clicking a row opens that record's detail panel; rows then show a pointer cursor while links, buttons and editable cells keep their own behavior.

### Print Settings <Badge type="tip" text="v2.4.0+" />

With [erupt-print](/en/modules/erupt-print) installed, a record can be printed from the table toolbar and from the record panel's "More" menu. A model without print templates opens the **built-in print preview**, headed by a settings bar; every change shows in the preview at once and is remembered in the browser, so the next print of any model starts from it, and the default print of a flow approval shares the same settings:

| Setting | Notes |
| --- | --- |
| Form style | Label above / label left |
| Columns | 1 – 4; a full-line model (`FormSize.FULL_LINE`) defaults to 1, every other to 3 |
| Border / border color | Cell borders on or off, and their color |
| Font size | 10 – 24 px |
| Title | Whether a title is printed above the form (the current menu name by default) |
| Paper size / orientation | A4 / A3 / A5 / Letter / auto, portrait or landscape |
| Margin | 0 – 50 mm |

In the preview, one-to-many, many-to-many and multi-form fields print as a sub-table built from their table columns, a tab tree prints the names of its checked nodes, and a combine field is a titled section. Printing writes the page into a hidden iframe that carries the site styles minus the dark / compact theme, so the layout reflows to the paper width instead of keeping the on-screen pixels. When print templates exist a "Select print layout" list comes first: "Default layout" is the built-in preview, the rest render through a template.

## Drawers <Badge type="tip" text="v2.3.0+" />

Every drawer in the app now shares one 44px header (the page header's height): title on the left, a small square close button on the right. The AI chat, notice center, Cube drill-down, flow launch, flow diagram, TPL and approval-detail drawers can be resized by dragging their inner edge, and each remembers its last width.

## Sign Back In When the Session Expires <Badge type="tip" text="v2.5.0+" />

When the session expires on a page that is already up (a request answers 401), the user is no longer sent to the login page. The request is held, a small dialog signs the same account back in (password, verify code and MFA included), and the held requests go out again with the new token — forms, open dialogs and loading states stay as they were. A 401 is only returned by the security interceptors before any handler runs, so the replay never repeats a write.

- One dialog however many requests hit the expiry; another tab signing in to the same account closes it and releases the held requests
- These still go to the login page: a token already dead when the page loads (a refresh), the menu failing to load, a lock screen, tenant sessions and sites with their own login page; after signing in the user returns to the page the refresh was heading for
- Logging out of an expired session goes to the login page
- When another tab signs in as someone else, the page stops with a notice that can only reload it, so nothing goes out under the wrong account

## Lock Screen and Profile <Badge type="tip" text="v2.3.0+" />

The avatar menu in the header gains three entries: **Profile** (change your own avatar and display name; the header updates in place), **Two-factor auth** (enrol a TOTP authenticator) and **Lock screen** (a full-window cover over the running page — tabs stay put, your password unlocks it, and a refresh keeps it locked). Profile and Lock screen are shown for platform accounts only, not for tenant sessions. See [User Management → Profile and Lock Screen](/en/modules/erupt-upms/user#profile-and-lock-screen).

![Lock screen](/ui/lock-screen.png)

The corner of the lock cover carries a set of **appearance controls** <Badge type="tip" text="v2.4.0+" />: a light / dark toggle, a skin picker and the theme color (preset swatches, a custom color and a reset). They share the saved choices with the settings drawer, so the appearance stays after unlocking; skin and theme color are branding and hide under `theme.customizable: false`, leaving only the light / dark toggle. Under a dark-only skin (Neon, Terminal) the light / dark toggle is hidden too <Badge type="tip" text="v2.5.0+" />.

## Install as a Desktop App (PWA) <Badge type="tip" text="v2.3.0+" />

Erupt installs as a progressive web app: the manifest is generated from the site config, the header doubles as the draggable window title bar, and `pwa.icon` / `pwa.shortcuts` / `faviconPath` are configurable. See [Install as a Desktop App (PWA)](/en/guide/pwa).

## Elsewhere in the Shell

| Capability | Notes |
| --- | --- |
| Watermark | Tiles "nickname-custom text-date" across the screen to discourage screenshots — see [Configuration](/en/guide/configuration) |
| Notifications | The bell in the header receives in-app notices live (requires [erupt-notice](/en/modules/erupt-notice)) |
| Help entry | The question mark can point at your own docs site, via `erupt-app.show-help-entry` / `help-doc-url` |
| Languages | 12 built in, switchable from the login page and the header |
| Fullscreen | One click to take the browser fullscreen |
| Copy | Every copy button also works on a plain http deployment: `navigator.clipboard` exists only in a secure context, so the shell falls back to selection copy when it is missing <Badge type="tip" text="v2.4.0+" /> |
| Mobile | The layout adapts; the tab bar and some toolbar buttons hide on narrow screens |

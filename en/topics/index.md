---
title: Topics
description: Erupt's "Topics" column — each issue takes a single core topic and weaves capabilities scattered across the source code, annotations, and modules into a readable, hands-on, competitor-comparable narrative.
outline: deep
---

# Topics

> Each issue takes a single core topic and weaves Erupt's capabilities — scattered across source code, annotations, and modules — into **a readable, hands-on, competitor-comparable** narrative.
>
> Cadence: roughly one issue per month.

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt WeChat Official Account" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · Official Account</div>
    <div class="topic-mp-qr__title">Scan to follow the Erupt official account</div>
    <p class="topic-mp-qr__desc">Each issue debuts here, along with release notes, source-code deep dives, and community case studies. Reply "<b>加群</b>" to join the user group, or "<b>入门</b>" for a 5-minute getting-started guide.</p>
    <div class="topic-mp-qr__hint">📚 Scroll down for published topics → Archive</div>
  </div>
</div>

<h2 class="topic-list__heading">Archive</h2>

<div class="topic-list">

<a class="topic-card" href="/topics/saved-view-layout">
  <div class="topic-card__index">#34</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Views</div>
    <h3 class="topic-card__title">A View a User Draws Has No Write Permission of Its Own</h3>
    <p class="topic-card__desc">Letting business users build their own boards usually means giving views permissions of their own. Erupt's saved views go the other way: a user layout is the JSON of a @Vis, and VisLayout lets it name only fields with a column or search entry in the table and write back only fields the edit form lets the user change and no @EruptScope owns, checked when saved and again on every write; a drag finds the view.&lt;id&gt; layout through EruptVisService and goes through the same three board / calendar / gantt endpoints, which now also call verifyIdPermissions. 8 layout types are offered, CUBE and TPL are not, and no new permission concept is added. The costs are stated plainly: not released yet, only one of Issue 17's four debts (row permission) is paid, board and calendar drags still skip whole-row validation and events, and models of erupt-cloud nodes cannot carry layouts.</p>
    <div class="topic-card__meta">
      <span>2026-12-05</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/sheet-view-no-new-write">
  <div class="topic-card__index">#33</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Views</div>
    <h3 class="topic-card__title">A Table You Can Fill In Added One Read Endpoint</h3>
    <p class="topic-card__desc">Turning a list into a table you type into usually means a batch save endpoint for the grid. Erupt's Vis.Type.SHEET goes the other way: every row is an edit form saved through the route the edit dialog already uses, EruptModifyController has 6 write routes before and after, and the approval gate and read-only mode apply unchanged; the Java changed for it in the main repository is 15 lines. The only addition is a read, POST /data/batch/{erupt} with IEruptDataService.findDataByIds, because a cell's initial value must not come from a list afterFetch has rewritten; 4 of the 6 data implementations override it with a single IN query, and an erupt-cloud node declares NodeCapability.BATCH or is read row by row. The costs are stated plainly: not released yet, saving several rows is not one transaction, a sheet does not read cellEdit, and the batch read ran on H2 only.</p>
    <div class="topic-card__meta">
      <span>2026-12-03</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/ai-tool-borrowed-permission">
  <div class="topic-card__index">#32</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI</div>
    <h3 class="topic-card__title">A Tool Has No Permission of Its Own</h3>
    <p class="topic-card__desc">The cheapest way to give an AI a tool is to call the service layer directly, which checks nothing because the interceptor in front of it does. This week Erupt added 15 tools to 7 modules and 0 new permission items: requireMenu and requireAiModel on EruptUserService make each tool ask its caller for what the page's route already asks for, and sending a notice equals clicking Add in the notice log; @AiToolbox(platform = true) keeps 21 tools in 7 classes for the platform, and a tenant's administrator is back within the menus of its package. The costs are stated plainly: not released yet, what the page does not check the tool does not check, the confirmation dialog is left to the model, and platform is per class.</p>
    <div class="topic-card__meta">
      <span>2026-12-02</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/site-settings-overlay">
  <div class="topic-card__index">#31</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">UPMS</div>
    <h3 class="topic-card__title">Blank Is a Value Too</h3>
    <p class="topic-card__desc">An admin's site settings page is usually a table: what it stores is what the site is. Erupt does the opposite and treats site settings as a patch: the 42 settings of EruptSiteSetting are stored as one JSON document in EruptSiteSettingStore, only the filled keys are delivered, and they are laid over app.js; a tenant's settings are then laid over the platform's field by field, with 3 platform-only fields whose rendering, storage and override all follow from one PlatformOnly declaration. The form has no boolean: a switch is on, off or blank. Read-only mode is the second implementation of EruptModifyGate, and maintenance mode hangs on LoginPolicy. The costs are stated plainly: not released yet, a patch cannot empty a value, other nodes lag by 30 seconds, and read-only mode guards three entry points.</p>
    <div class="topic-card__meta">
      <span>2026-11-25</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/ai-tool-request-context">
  <div class="topic-card__index">#30</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI</div>
    <h3 class="topic-card__title">The Scope Is Not a Tool Parameter</h3>
    <p class="topic-card__desc">When an AI chat queries business data, "which project" usually becomes a tool parameter for the model to fill in. Erupt does the opposite: none of the 8 model tools in erupt-ai-claw takes a scope, the pick made in the page header enters MetaContext with the request, LlmCore restores the chat's context before every tool runs, and EruptScopeService re-checks it as it does for a page request; KbScope in erupt-ai-rag is the first module to benefit. Before the fix the symptom was a refusal, not a leak. The costs are stated plainly: not released yet, the model cannot switch scope, the delete tool skips the row-level check, and external MCP tools do not get the scope.</p>
    <div class="topic-card__meta">
      <span>2026-11-17</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/modify-gate-approval">
  <div class="topic-card__index">#29</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Flow</div>
    <h3 class="topic-card__title">Approval Is Not a Status Column</h3>
    <p class="topic-card__desc">The usual way to put approval on a table is to write the row first and add a status column. Erupt does the opposite: EruptModifyGate, 3 default methods in erupt-core, takes the change over after the power check and before the write, and the response is INFO rather than SUCCESS. FlowModifyGate in erupt-flow stores it in a flow instance; edits and deletes reach the table only once approved, and the row is frozen meanwhile. Writes that skip the gate, such as import and cell edit, are refused in the pipeline by FlowPostDataProxy, while the flow's own commit passes through FlowCommit; the approved change is written as the initiator in a transaction of its own. The cost is stated: not released yet, the gate covers three HTTP entry points only, and remote models are excluded.</p>
    <div class="topic-card__meta">
      <span>2026-11-15</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/thin-node-protocol-v2">
  <div class="topic-card__index">#28</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cloud</div>
    <h3 class="topic-card__title">Don't Write Validation Eight Times</h3>
    <p class="topic-card__desc">A protocol upgrade usually gives the client more to do; node protocol v2 in erupt-cloud does the opposite. A node declares only the attributes it sets and receives only signed, checked and normalized calls. NodeBuilds completes a build and reads it back strictly with the annotation types, NodeRequestNormalizer turns every value into the type its field stores and refuses an object where a scalar goes, NodeDrillService turns drills into plain conditions; the eight languages of erupt-sdk shrank by a net 26,562 lines. A v2 node that meets an older server stops registering instead of falling back. The cost is stated: not released yet, the Java node is still v1, and the server becomes a single point.</p>
    <div class="topic-card__meta">
      <span>2026-11-11</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/module-center-menu-reconcile">
  <div class="topic-card__index">#27</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Modules</div>
    <h3 class="topic-card__title">Switching a Module Off Is Not an Uninstall</h3>
    <p class="topic-card__desc">With 46 modules installed, a newcomer faces a wall of menus. The module center in erupt-upms is not a plugin market: switching a module off is one column, e_upms_module.enabled, and the work is done by EruptMenuSeeder. It skips unchanged modules by fingerprint, otherwise merges every menu field three ways (database, last written, now declared) and keeps administrator edits; switching off takes the same path and disables menus instead of hiding them, since a hidden menu still grants access. The cost is stated: only the entrance closes, beans, endpoints and jobs keep running.</p>
    <div class="topic-card__meta">
      <span>2026-11-04</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/share-link-scoped-session">
  <div class="topic-card__index">#26</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Share</div>
    <h3 class="topic-card__title">A Public Link Should Not Be a Second Auth System</h3>
    <p class="topic-card__desc">The easy way to let a stranger submit data is an anonymous endpoint. erupt-share does the opposite: opening a link mints an ordinary session in the issuer's name, then SessionScopeGuard narrows it to one form through a 22-route whitelist. A link never exceeds its issuer, disabling it ends issued sessions, failures are rate limited per IP, and visits are counted in one UPDATE. The cost is stated: the visitor session still writes data in the issuer's name.</p>
    <div class="topic-card__meta">
      <span>2026-11-02</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/ai-dev-requirement-pool">
  <div class="topic-card__index">#25</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI Dev</div>
    <h3 class="topic-card__title">A Badge for the Coding Agent</h3>
    <p class="topic-card__desc">Getting AI to write code is easy; authorization and delivery are hard. erupt-ai-dev builds no permission system for the agent: each run gets a DevMcpGrants token pointing at one requirement, accepted by erupt-ai's /mcp through McpAuthenticator, with data access borrowed from the creator's AI roles. Review, acceptance and delivery are plain @RowOperation, self-review off by default; multi-repo delivery rebases everything first and pushes nothing on any conflict. The costs are stated: the agent runs as the server account, and what it reads goes to the model provider.</p>
    <div class="topic-card__meta">
      <span>2026-10-28</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/runtime-config-property-source">
  <div class="topic-card__index">#24</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Config</div>
    <h3 class="topic-card__title">A Config Center Doesn't Have to Be Another Service</h3>
    <p class="topic-card__desc">The admin's "system settings" is usually a key/value table plus a getConfig helper: callers run their own cache, and it knows nothing of application.yml. erupt-config adds no read API; the items become the front-most PropertySource of the Spring environment, loaded over JDBC by EruptConfigEnvironmentPostProcessor before any bean exists and read unchanged by @Value and @ConfigurationProperties. A save swaps the whole layer, sets @Value fields again and publishes EruptConfigRefreshedEvent; other nodes follow by Redis broadcast or by polling an aggregate signature. Costs are stated up front: no versions, canary or approval, secrets masked but not encrypted, SpEL and constructor injection resolved only at startup.</p>
    <div class="topic-card__meta">
      <span>2026-10-21</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/saml-sso-jdk-only">
  <div class="topic-card__index">#23</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">SSO</div>
    <h3 class="topic-card__title">The Hard Part of SAML Is Refusing</h3>
    <p class="topic-card__desc">The usual reflex for enterprise SAML is "find a mature library" — but a library only solves the mathematics of XML signatures; whether a response may log in depends on what you check around verification and in what order. SsoSamlService in erupt-sso is 406 lines on the JDK's javax.xml.crypto.dsig alone: one-use state, InResponseTo, Destination, audience and validity window, a signature that references only itself, an ID resolvable only on the signed element to stop signature wrapping, and encrypted assertions refused outright. Costs are stated up front: no assertion decryption, no signed AuthnRequest, no single logout, and Erupt cannot be the IdP.</p>
    <div class="topic-card__meta">
      <span>2026-10-20</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/webhook-after-commit">
  <div class="topic-card__index">#22</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Webhook</div>
    <h3 class="topic-card__title">Don't Notify Anyone Before the Transaction Commits</h3>
    <p class="topic-card__desc">The easiest way to push a data change elsewhere is an HTTP call in DataProxy#afterAdd — which runs before commit and parks the request thread on the receiver. erupt-webhook goes the other way: it subscribes to the EruptAddEvent / EruptEditEvent / EruptDeleteEvent the pipeline already publishes, matches subscriptions only AFTER_COMMIT, and a background worker signs with HMAC-SHA256, tries 3 times and logs each delivery; rolled-back writes notify no one. The subscription and log tables are ordinary @Erupt models. Costs stated up front: no durable queue, the subscription cache refreshes on the local node only, masking covers PASSWORD fields only.</p>
    <div class="topic-card__meta">
      <span>2026-10-19</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/erupt-scope-workspace">
  <div class="topic-card__index">#21</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Scope</div>
    <h3 class="topic-card__title">"The Current Project" Should Not Be a where Clause</h3>
    <p class="topic-card__desc">In multi-project, multi-cluster admins, "current scope" is usually a front-end dropdown plus hand-written filters on every table. @EruptScope declares the scope as an ordinary @Erupt form class: the client sends one value, EruptScopeService re-validates it against the current user's options on every request and rewrites list queries, by-id checks and adds / edits, and a required scope is never guessed. Limits stated up front: a scope is not a permission; keeping users apart still takes per-user options or data permissions.</p>
    <div class="topic-card__meta">
      <span>2026-10-19</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/cloud-node-protocol">
  <div class="topic-card__index">#20</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cloud</div>
    <h3 class="topic-card__title">A Node Is Not a Spring App, It Is a Protocol</h3>
    <p class="topic-card__desc">In a traditional distributed admin, every service you add means wiring the gateway, tokens and permissions once more. erupt-cloud bets the other way: the server handles login, menus, validation, Excel and attachments, and a node hands over only a model description and data access; forwards are HMAC-signed by CloudSignature, and Erupt-Enforced says which checks the server already ran. Thin enough that erupt-cloud-node-lite is about 2,400 lines with no Spring. Costs stated up front: the protocol is still Draft v0, the lite node lacks sub-tables, trees and file upload, and the cross-language conformance suite lives in a separate repo.</p>
    <div class="topic-card__meta">
      <span>2026-10-16</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/declared-limits-server-side">
  <div class="topic-card__index">#19</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Validation</div>
    <h3 class="topic-card__title">Declare Once, Enforce Everywhere</h3>
    <p class="topic-card__desc">Field rules in most low-code platforms are UI settings in a designer: the browser stops you, a direct call to the write endpoint may not. Erupt's @Edit is one annotation read by both the page and the server, and EruptValueValidator runs the declared options, lengths, number ranges and date bounds again inside the write pipeline: 8 component types, 5 write entry points, sub-table rows and Excel import included. The costs are written down too: time-type pickers aren't bound-checked, and choice-validate on by default refuses old out-of-range writes.</p>
    <div class="topic-card__meta">
      <span>2026-10-15</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/record-revision-pipeline-event">
  <div class="topic-card__index">#18</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">History</div>
    <h3 class="topic-card__title">Change History Belongs to No DataProxy</h3>
    <p class="topic-card__desc">Field history in business code usually means one xxx_history per model. erupt-revision bets the other way: no DataProxy, just the EruptEditEvent the pipeline already publishes, with a field-level diff written in the caller's transaction. Rollback re-enters updateEruptData so validation and hooks still run, and the rollback is itself recorded. Gaps stated up front: drag sorting publishes no event, writes that bypass the pipeline are invisible, and a failed history write only logs a warning.</p>
    <div class="topic-card__meta">
      <span>2026-10-08</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/vis-one-query-many-views">
  <div class="topic-card__index">#17</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Views</div>
    <h3 class="topic-card__title">One Table, Eight Views</h3>
    <p class="topic-card__desc">Mingdaoyun, Jiandaoyun and Yida make views objects of the platform, each with its own filter and grouping. @Vis bets the other way: a view is a projection of one TableQuery, row-level permission in DataProxy#beforeFetch applies to all 8 view types at once, and column statistics share assembleQuery with the list. The gap is written down too: board, calendar and Gantt drags skip whole-row validation and verifyIdPermissions.</p>
    <div class="topic-card__meta">
      <span>2026-10-03</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/remote-table-as-storage">
  <div class="topic-card__index">#16</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Data Source</div>
    <h3 class="topic-card__title">When the Data Isn't in Your Database</h3>
    <p class="topic-card__desc">When data lives in DingTalk Notable, Feishu Bitable, Airtable or someone else's REST API, Yida, Mingdaoyun and Jiandaoyun answer with "connector + sync". Erupt bets the other way: don't move the data, swap the engine — one @EruptDataProcessor line, and validation, DataProxy, permissions and logging stay on one pipeline; any REST API's quirks fold into 8 EruptHttpAdapter hooks. The costs are written down too: a 5,000-row cap, equality-only push-down by default, beforeFetch understood only as equality fragments, and no transactions across HTTP.</p>
    <div class="topic-card__meta">
      <span>2026-10-02</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/typed-decision">
  <div class="topic-card__index">#15</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Decision</div>
    <h3 class="topic-card__title">Putting AI Judgements Back Inside an if Statement</h3>
    <p class="topic-card__desc">Workflow LLM nodes emit a paragraph, and a downstream branch tries to guess what it meant. erupt-ai-decision answers only three typed questions — NOUL yes/no, CHOICE pick-one, SCORE ordered levels — each with a probability distribution, and "not sure" is an Optional.empty() branch. Set against Yida, Jiandaoyun, JeecgBoot and Dify: the model says how much it looks like, the code says whether it counts, and the threshold always lives in your if.</p>
    <div class="topic-card__meta">
      <span>2026-10-01</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/generator-reads-database">
  <div class="topic-card__index">#14</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Generator</div>
    <h3 class="topic-card__title">Generating Models from an Existing Database</h3>
    <p class="topic-card__desc">In Issue 05 we said Erupt has no verb called "generate." Now erupt-generator can read an existing database backwards, turning a column comment like "0-unpaid 1-paid" into a @ChoiceType and a foreign-key constraint into a reference annotated on the real column. The two don't conflict: RuoYi and JeecgBoot turn one table into a full stack of layers; Erupt turns one table into exactly one @Erupt class, never writes into your source tree, and leaves no runtime trace. Generate once, then step aside.</p>
    <div class="topic-card__meta">
      <span>2026-09-23</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/identity-without-security-stack">
  <div class="topic-card__index">#13</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Identity</div>
    <h3 class="topic-card__title">A Login Chain Without Spring Security</h3>
    <p class="topic-card__desc">The usual way to add SSO is to pull in spring-security-oauth2-client, write a SecurityFilterChain, and pick a JWT library. Erupt pulled in none of them. Not out of a taste for reinventing wheels, but because once the login chain is split across Filters and external starters, "can this account get in?" stops being a single judgment. This issue walks the seven-step login chain Erupt runs on its own: the SSO provider is an @Erupt table rather than YAML, id_token is never read, tokens never enter the URL, and the lockout key is account+IP, not account.</p>
    <div class="topic-card__meta">
      <span>2026-09-21</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/remote-sftp-boundary">
  <div class="topic-card__index">#12</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Remote Access</div>
    <h3 class="topic-card__title">Security Boundaries for Remote Hosts</h3>
    <p class="topic-card__desc">Opening an SSH terminal in the browser has two mature paths: a bastion like JumpServer, with its own account system and audit trail, or a panel like 1Panel or BT Panel, which is root the moment it is installed and has almost no boundary. Erupt bets on a third: a remote host is an ordinary @Erupt model that goes through the same menu permissions, the same DataProxy, the same row filtering, with no new account table and no resident process. The price is drawing every security line yourself. This issue lays them out one by one, including two things we deliberately do not do.</p>
    <div class="topic-card__meta">
      <span>2026-09-18</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/record-comment-crosscut">
  <div class="topic-card__index">#11</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Record Comment</div>
    <h3 class="topic-card__title">Why Comments Don't Bind to Business Tables</h3>
    <p class="topic-card__desc">Everyone who builds back offices has added a remark column to some table, then remark_user and remark_time, then an xxx_comment child table, and then done it all again for the next entity. Yida hangs comments on workflow nodes; Jiandaoyun hangs them on forms. Erupt bets the other way: one table that knows no business entity, addressed by (model name, primary key string). And in a multi-node deployment the record lives on the node while the comment lives at the center, which is what forced the cloudProxy switch on @EruptRouter.</p>
    <div class="topic-card__meta">
      <span>2026-09-17</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/cell-edit-whole-row">
  <div class="topic-card__index">#10</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cell Edit</div>
    <h3 class="topic-card__title">Why Cell Edits Run the Whole-Row Pipeline</h3>
    <p class="topic-card__desc">Back-office tables are converging on spreadsheet-style UIs: double-click, edit one field in place. Great experience, but on the server it opens a write path that carries a single field. Cross-field rules never run, DataProxy receives a truncated entity, read-only becomes decorative, and the display values afterFetch filled in get written back. Erupt bets the other way: cell editing does not get a path of its own. It loads the whole row, applies a patch, and runs the full edit pipeline again. All seven gates sit on the server.</p>
    <div class="topic-card__meta">
      <span>2026-09-16</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/topics/model-atlas-audit">
  <div class="topic-card__index">#09</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Model Atlas</div>
    <h3 class="topic-card__title">Model Atlas as a Static Audit</h3>
    <p class="topic-card__desc">Low-code platforms draw model relationship diagrams mostly to look professional. erupt-atlas bets the other way: the diagram is a by-product, and the real output is a static audit of the runtime registry: circular dependencies (Tarjan SCC), shared physical tables, orphan models, models with no menu attached, and permissions declared but never grown into a button. Three REST endpoints return structured JSON that a person can read and CI can assert on.</p>
    <div class="topic-card__meta">
      <span>2026-09-15</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/annotation-language-injection">
  <div class="topic-card__index">#08</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Annotation DX</div>
    <h3 class="topic-card__title">What you write in an annotation isn't a string — it's code with syntax</h3>
    <p class="topic-card__desc">The favorite rebuttal against annotation-based low-code is "annotations just turn SQL into unhighlighted dumb strings." Erupt bets the reverse — it uses JetBrains @Language to inject 10 embedded languages (hql/sql/VTL/markdown/java…) into its own annotation attributes, so a single sql="..." gets highlighting, completion, and error checking in IntelliJ; @Comment then makes the same attribute self-describing for both humans and AI.</p>
    <div class="topic-card__meta">
      <span>2026-07-01</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/bytecode-designer">
  <div class="topic-card__index">#07</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Runtime Designer</div>
    <h3 class="topic-card__title">ByteBuddy × JsonAnnotationProxy × @EruptDataProcessor: We built a designer, but it compiles into a real @Erupt class</h3>
    <p class="topic-card__desc">Nearly every online form designer stores the design as a JSON DSL and renders it at runtime through an interpreter. erupt-designer bets the opposite way — at runtime the design is compiled by ByteBuddy into a real @Erupt class, reusing the exact same pipeline as a hand-written entity: Gson, reflection, validation, DataProxy, @EruptFlow. No restart, no generated code, no interpreter.</p>
    <div class="topic-card__meta">
      <span>2026-06-17</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/security-defaults">
  <div class="topic-card__index">#06</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Secure by Default</div>
    <h3 class="topic-card__title">@Power × SHA512+Salt × PowerHandler: in low-code, "security" shouldn't be the column you fill in right before launch</h3>
    <p class="topic-card__desc">For most domestic admin frameworks, security is a "configure it before launch" checklist — RBAC, button permissions, password encryption are all to-do items. Erupt bets the reverse: security is the default value of an annotation. @Power defaults export/importable to false, PowerHandler enforces at runtime, and passwords migrate from MD5 to SHA-512+Salt automatically on the next change — no downtime, no rehash script.</p>
    <div class="topic-card__meta">
      <span>2026-06-10</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/controllable-low-code">
  <div class="topic-card__index">#05</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Design Philosophy</div>
    <h3 class="topic-card__title">Annotation × Spring × Git: the most controllable low-code platform — no verb called "generate"</h3>
    <p class="topic-card__desc">Chinese low-code = drag-and-drop canvases or on-platform Node.js editors, all built for business operators. Erupt bets on the opposite lane — low-code for backend engineers: annotations are the config, extension points are Spring beans, the source of truth lives in Git, and the framework writes zero bytes into your source tree. 17 LLMs + A2A + memory + @AiToolbox ship as default dependencies, not AI add-ons.</p>
    <div class="topic-card__meta">
      <span>2026-06-01</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/cube-llm">
  <div class="topic-card__index">#04</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Cube × LLM</div>
    <h3 class="topic-card__title">Let the BI dashboard answer "why did it change" — the new shape of Erupt Cube × LLM</h3>
    <p class="topic-card__desc">Traditional BI tools give you the "what"; Erupt Cube × LLM gives you the "why". The @EruptCube annotation defines a semantic layer, and the LLM grows three eyes alongside the domain model (cubeList → cubeMetadata → cubeQuery): it writes the SQL, renders the chart, and produces the attribution. This issue stitches together the AI Harness from #01 and the "annotation-first" narrative from #03.</p>
    <div class="topic-card__meta">
      <span>2026-05-28</span>
      <span>·</span>
      <span>11 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/jpa-superset">
  <div class="topic-card__index">#03</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI × Flow × Cloud</div>
    <h3 class="topic-card__title">While MyBatis-Plus still battles SQL DSLs, Erupt wraps a whole admin infrastructure around JPA</h3>
    <p class="topic-card__desc">In Erupt, a single @Entity grows ten identities — UI, RBAC, REST API, auto DDL, i18n, DataProxy, lambda queries, AI Agent, workflow engine, cross-service aggregation. The annotation is the config surface; metadata = UI = API = LLM Tool.</p>
    <div class="topic-card__meta">
      <span>2026-05-25</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/annotation-vs-canvas">
  <div class="topic-card__index">#02</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">Design Philosophy</div>
    <h3 class="topic-card__title">@Erupt × DataProxy × Handler: why we did not go with a drag-and-drop canvas</h3>
    <p class="topic-card__desc">While DingTalk Yida, Jiandao Cloud, and JeecgBoot all bet on "canvas" or "canvas-generates-code", Erupt still bets on the source code itself — a single @Erupt annotation, a DataProxy&lt;T&gt; extension point, and a set of Handler interfaces. This issue explains why.</p>
    <div class="topic-card__meta">
      <span>2026-05-22</span>
      <span>·</span>
      <span>9 min read</span>
    </div>
  </div>
</a>

<a class="topic-card" href="/en/topics/50-llm-a2a-memory">
  <div class="topic-card__index">#01</div>
  <div class="topic-card__body">
    <div class="topic-card__tag">AI Harness</div>
    <h3 class="topic-card__title">50+ LLMs × A2A × Memory: how Erupt's AI Harness came to life</h3>
    <p class="topic-card__desc">17 providers, the A2A cross-agent protocol, cross-session Memory, plus a Tool / MCP call you can wire up with a single Java annotation — why we believe a Java backend shouldn't be locked into the "AI app generator" narrative of products like ToolJet.</p>
    <div class="topic-card__meta">
      <span>2026-05-22</span>
      <span>·</span>
      <span>10 min read</span>
    </div>
  </div>
</a>

</div>

:::tip Want to submit a topic?
A topic is not a changelog or a module manual — it tells the story of **how a single idea takes shape inside Erupt**.
If your Erupt journey carved out a unique path, propose it on [GitHub Discussions](https://github.com/erupts/erupt/discussions); accepted ideas will be published as a Topic.
:::

<style>
.topic-mp-qr {
  display: flex;
  gap: 20px;
  align-items: center;
  margin: 24px 0 40px;
  padding: 20px 24px;
  border: 2px solid #14120B;
  background: #FFF9EE;
  box-shadow: 5px 5px 0 #14120B;
}
.dark .topic-mp-qr {
  border-color: #F0E8D6;
  background: #201C12;
  box-shadow: 5px 5px 0 #F0E8D6;
}
.topic-mp-qr img {
  width: 120px;
  height: 120px;
  border: 1.5px solid #14120B;
  object-fit: cover;
  flex-shrink: 0;
}
.topic-mp-qr__body { flex: 1; min-width: 0; }
.topic-mp-qr__tag {
  display: inline-block;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: .05em;
  padding: 2px 8px;
  background: #4FC8EC;
  color: #14120B;
  border: 1.5px solid #14120B;
  margin-bottom: 8px;
}
.topic-mp-qr__title {
  font-size: 18px;
  font-weight: 800;
  margin-bottom: 6px;
}
.topic-mp-qr__desc {
  margin: 0 0 8px;
  color: #5C5647;
  font-size: 14px;
  line-height: 1.6;
}
.dark .topic-mp-qr__desc { color: #B0A78F; }
.topic-mp-qr__hint {
  font-size: 12px;
  color: rgba(20, 18, 11, .5);
}
.dark .topic-mp-qr__hint { color: rgba(240, 232, 214, .5); }
@media (max-width: 640px) {
  .topic-mp-qr { flex-direction: column; text-align: center; }
  .topic-mp-qr img { width: 140px; height: 140px; }
}

.topic-list__heading {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 1px;
  border: none !important;
  padding: 0 !important;
  margin: 8px 0 16px !important;
}
.topic-list__heading::before {
  content: '';
  width: 8px;
  height: 8px;
  background: #4FC8EC;
  border: 1.5px solid #14120B;
  flex-shrink: 0;
}

.topic-list {
  margin: 32px 0;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.topic-card {
  display: flex;
  gap: 20px;
  padding: 24px;
  border: 2px solid #14120B;
  background: #FFFFFF;
  text-decoration: none !important;
  color: inherit;
  transition: transform .15s, box-shadow .15s;
}
.dark .topic-card {
  border-color: #F0E8D6;
  background: #201C12;
}
.topic-card:hover {
  transform: translate(-2px, -2px);
  box-shadow: 6px 6px 0 #14120B;
}
.dark .topic-card:hover {
  box-shadow: 6px 6px 0 #F0E8D6;
}
.topic-card__index {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 32px;
  font-weight: 800;
  line-height: 1;
  color: rgba(20, 18, 11, .18);
  letter-spacing: -1px;
  min-width: 64px;
}
.dark .topic-card__index { color: rgba(240, 232, 214, .22); }
.topic-card__body { flex: 1; }
.topic-card__tag {
  display: inline-block;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: .05em;
  padding: 2px 8px;
  background: #4FC8EC;
  color: #14120B;
  border: 1.5px solid #14120B;
  margin-bottom: 8px;
}
.topic-card__title {
  margin: 0 0 8px;
  font-size: 18px;
  font-weight: 800;
  line-height: 1.4;
  color: var(--vp-c-text-1);
}
.topic-card__desc {
  margin: 0 0 12px;
  color: #5C5647;
  font-size: 14px;
  line-height: 1.6;
}
.dark .topic-card__desc { color: #B0A78F; }
.topic-card__meta {
  display: flex;
  gap: 8px;
  font-size: 12px;
  color: rgba(20, 18, 11, .5);
}
.dark .topic-card__meta { color: rgba(240, 232, 214, .5); }
.topic-card__meta a {
  color: inherit;
  font-weight: 700;
  text-decoration: underline;
  text-decoration-color: #4FC8EC;
  text-decoration-thickness: 2px;
  text-underline-offset: 3px;
}
</style>

---
title: "Protocol v2 × NodeBuilds × NodeRequestNormalizer: Validation Written in 8 Languages Is 8 Validations That Can Each Be Wrong"
description: "The erupt-cloud node protocol moved to v2 and the node SDKs lost 26,000 lines. This issue covers the three server classes behind it: completing and strictly reading back a build, normalizing every value to the type its field stores, turning drills and link trees into plain conditions, and why a v2 node stops registering instead of falling back."
outline: deep
---

# Issue 28 · Don't Write Validation Eight Times

> A protocol upgrade usually gives the client more to do. Node protocol v2 in erupt-cloud goes the other way: **a node declares only the attributes it sets and receives only signed, checked and normalized calls**. Defaults, validation, type coercion and drill translation all move back to the server, written once, in Java. In one merge `erupt-sdk` shrank by a net 26,562 lines, and the 2137-line JSON Schema embedded in each of 8 languages is gone.
>
> _Published 2026-11-11 · ~10 min read_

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

[Issue 20](/topics/cloud-node-protocol) argued that a node is not a Spring app, it is a protocol. Once the protocol existed, the `erupt-sdk` repository grew eight node SDKs: Python, Go, TypeScript, PHP, .NET, Rust, Ruby and Swift.

Then the problem showed up. In protocol v1 the server *may* have done a node's checks (it says so through the signed `Erupt-Enforced` header), and a node keeps its own copy for older servers that do not. So every SDK repeated the same work: validate annotation JSON against an embedded JSON Schema, merge defaults, check power, check queries and records, turn strings into dates and numbers, turn drill headers into conditions.

One set of rules, written once per language. Commit `b0a5cb87c` on November 9 (22 files, +1770 / −56) turned that around. The claim of this issue:

> **Cross-language consistency cannot be held by "every language implements it correctly". It can be held by keeping the rules in one place and leaving every other place to receive the result.**

## 2. Two protocols: the node guards itself, or the node receives finished goods

The division of labour in `erupt-cloud/PROTOCOL.md` §12.1, in four rows:

| Concern | v1: the node does it | v2: the server does it, the node receives |
|---|---|---|
| Model description (build) | Validate against the schema, merge `erupt-node-defaults.json`, send complete JSON | Send declared attributes only; the server completes and reads back |
| Power | Call back `erupt-power` and compare | The user's rights **and** the `power` the node declares, already enforced |
| Conditions and records | Check fields, operators, not-null, length; coerce types | Every value already in the JSON type its field stores |
| Drills, link trees, dependent pickers | Parse `Drill*` headers, `linkTreeVal`, `dependValue` | Plain `EQ` / `IN` / `NULL` conditions |

What is left on a v2 node? §12.6 is short: verify the signature; test every field name it puts into a query for membership and bind every value as a parameter; apply tenant and row scope, a `@Vis` view's `filter`, a drill's `linkCondition`; run `DataProxy` hooks and row operations. **Only what the node alone can do**: store rows, run its own code, speak its own query language.

## 3. Countable facts: how much the SDKs lost

Merge #20 in `erupt-sdk` (feat/protocol-v2): 135 files, +9,246 / −35,808.

| What was deleted | Lines |
|---|---|
| `erupt-annotations.schema.json` embedded in 7 languages, 2137 lines each | 14,959 |
| `erupt-node-defaults.json` embedded in 7 languages, 1577 lines each | 11,039 |
| `Embedded.swift`, which compiled both into Swift source | 3,724 |
| Total: copies of the rules, nothing else | 29,722 |

The main server code added for it is three classes: `NodeRequestNormalizer` at 397 lines, `NodeBuilds` at 171, `NodeDrillService` at 135, plus three tests totalling 479 lines. 703 lines of Java replace a copy maintained in each of eight directories.

## 4. Capability one: a build declares only what it sets, the server reads it back strictly

A v2 node answers `GET /build/{erupt}` with only the attributes it **sets**, in `eruptJson` and in every `eruptFieldJson`. `xyz.erupt.cloud.server.util.NodeBuilds` completes them, on different paths for v1 and v2:

```java
public static void complete(EruptBuildModel build, CloudProtocol protocol) {
    for (EruptModel model : models(build)) {
        if (protocol == CloudProtocol.V2) {
            completeStrict(model);
        } else {
            completeFields(model);
        }
    }
}

private static void completeStrict(EruptModel model) {
    String name = model.getEruptName();
    try {
        model.setEruptJson(AnnotationProcess.completeJsonStrict(Erupt.class,
                Optional.ofNullable(model.getEruptJson()).orElseGet(JsonObject::new)));
    } catch (AnnotationProcess.AnnotationJsonException e) {
        throw invalid(name, e);
    }
    // each field likewise, then resolveAutos(field)
}
```

`xyz.erupt.core.proxy.AnnotationProcess#completeJsonStrict` arrived in the same batch (`13d304d20`): it reads the JSON back as the annotation itself, then fills in the annotation's defaults. What does not read back is refused: an enum value the annotation does not declare, a number where a boolean goes, an object where an array goes. The exception names the attribute path and the offending value, the browser shows `Invalid build of Article.title: ...`, and that build is not cached.

No second validator was introduced. The JSON Schema files are generated from the annotation types in the first place; the server reads with the annotation types directly, so it validates against the source and not against an export of the source.

One more detail. `@View(type = AUTO)`, `@Search(operator = AUTO)` and `@BoolType(type = AUTO)` are resolved for a local erupt by proxy classes that read the Java field, and a node has no Java field. Commit `a9a1c17cf` moved those three rules unchanged into static methods, `ViewProxy.byEdit`, `SearchProxy.byDate` and `BoolTypeProxy.byNotNull` (in `xyz.erupt.core.proxy.erupt_field` and its `type` subpackage), and `NodeBuilds.resolveAutos` calls the same methods. A local model and a remote node cannot resolve AUTO differently.

## 5. Capability two: every value arrives as the type its field stores

What a browser sends is untidy: a number may be a string, a reference is an `{id, label}` object, a date carries milliseconds. In v1 each SDK coerced on its own; in v2 `xyz.erupt.cloud.server.util.NodeRequestNormalizer` does it once. Its `scalar` method holds the most important comment in this issue:

```java
// a node builds its query from these: an object or a list where one value goes is refused, never passed on
if (!value.isJsonPrimitive()) throw incorrectFormat(edit);
String text = value.getAsString();
if (NUMBERS.contains(type)) {
    if (StringUtils.isBlank(text)) return JsonNull.INSTANCE;
    try {
        return new JsonPrimitive(new BigDecimal(text.trim()));
    } catch (NumberFormatException e) {
        throw new EruptApiErrorTip(R.error(edit.title() + " " + I18nTranslate.$translate("erupt.must.number")));
    }
}
if (type == EditType.BOOLEAN) {
    if (value.getAsJsonPrimitive().isBoolean()) return value;
    if ("true".equalsIgnoreCase(text) || "false".equalsIgnoreCase(text)) return new JsonPrimitive(Boolean.parseBoolean(text));
    throw incorrectFormat(edit);
}
if (type == EditType.DATE) return new JsonPrimitive(date(edit, text.trim()));
return new JsonPrimitive(text);
```

An object or an array where one value goes is refused, not forwarded. The reason is concrete: picture a document-database node that puts `{"$ne": null}` into its query as sent, where it becomes an operator. The server does not know what storage sits behind a node, so it guarantees one thing: **the shape of a value that reaches a node is fixed**.

Conditions have fixed shapes too (§12.4): `RANGE` is always two non-empty bounds, `IN` is always a non-empty array, `LIKE` carries the text the user typed (the node adds wildcards and escapes), and `expression` is always present. Drills go through `xyz.erupt.cloud.server.service.NodeDrillService`: it checks the drill is declared in the source model's build, reads the source row, and adds an `EQ` on `link.joinColumn`; a `drill` member the browser writes into the body is dropped first.

:::tip The counter-intuitive part
A v2 node that meets an older server **does not fall back to v1**. It logs an error and stops registering (§12.2). That looks less robust, but a thin node that can be downgraded is a node with no validation: it has already deleted the checks, so a fallback would let unchecked requests land on storage. For the same reason the server refuses instances of one node name speaking two protocol versions (`EruptNodeMicroservice`); an upgrade means stopping the old instances, then starting the new.
:::

The negotiation itself is one enum, `xyz.erupt.cloud.common.node.CloudProtocol`: no version means `V1`, an unknown version makes `of()` return `null`, and `EruptMicroserviceController#registerNode` refuses the registration on that; every registration is answered with a `RegisterAnswer` carrying the newest version the server speaks.

## 6. How does it compare with JeecgBoot microservices / RuoYi-Cloud / Yida?

We have not tested these platforms item by item. The middle column lists **questions worth asking when choosing**, not conclusions; their official documentation is the reference.

| Dimension | Chinese counterparts: what to ask | Erupt (protocol v2) |
|---|---|---|
| Input validation in a sub-service | JeecgBoot microservices, RuoYi-Cloud: does each service pull in a shared validation library? What about a service not written in Java? | The server validates once and the node receives normalized values; the SDKs in 8 languages carry no validator |
| How a rule change spreads | Change one validation rule: how many services are released? | Change the annotation and upgrade the server; SDKs no longer embed the schema or the defaults |
| Connecting external systems | Yida, Jiandaoyun connectors / custom APIs: which side coerces field types? Who stops an object sent where a scalar goes? | `NodeRequestNormalizer` refuses it before forwarding |
| Version mismatch | Is behaviour defined when old and new versions run together? | Negotiated at registration; an unknown version is refused, one node name cannot mix versions |
| Rights a model declares | A model switches delete off: does each service hold that line, or one place? | The server enforces the user's rights and the node's declared `power`, also for in-process callers (AI tools, workflows) |

### Costs and limits

- **Not released yet.** The v2 server lives on the `develop` branch and is not in 2.4.0; a v2 SDK needs a server that speaks v2.
- **The Java node is still v1.** `erupt-cloud-node` and `erupt-cloud-node-lite` send no `protocolVersion` and are served as before. v2 is, for now, about the eight languages of `erupt-sdk`.
- **The server becomes a single point.** A bug in a normalization rule reaches every node; one fix covers them all, but there is no second line of defence, which is why §12.6 still makes a node test field names for membership and bind values as parameters.
- **Per-user rights are out of scope.** The declared `power` is read from the server's cached build (per language, one minute), not per user; a node that switches rights per user still checks those itself.
- **Some wire formats are open.** `WEEK` / `QUARTER` dates, how `MULTI_CHOICE` / `TAGS` are stored, and sub-table rows travel as the browser writes them (open questions 5–7 in §13).

## 7. Up and running in 5 minutes

The full path from an empty project to a working admin page is its own page:

**→ [Quick Start](/guide/quick-start)**

That page starts the server. A node is another process; install steps and a minimal example per language are under [erupt-sdk](/en/modules/erupt-sdk/). For Python the dependency is one line:

```bash
pip install erupt-sdk
```

An SDK registers with `"protocolVersion": 2` on its own; there is nothing to configure. When the server cannot answer v2 the node reports an error and stops registering. That is expected: upgrade the server. The full list of what the server does for a node is on [Cloud Server](/en/modules/cloud-server).

## 8. Next issue

The "batch edit" topic announced last time moves to the next issue: #447 added batch edit to lists, where you select rows and write one value to one field. It looks like `UPDATE ... WHERE id IN (...)`, but in the source every row goes through the cell-edit pipeline and any rejected row rolls the whole batch back. **Why a batch operation should not bypass the pipeline** is next.

---

:::info Join the discussion
Source covered in this issue: `erupt-cloud/PROTOCOL.md` §12, `erupt-cloud/erupt-cloud-common/.../node/CloudProtocol.java`, `.../model/RegisterAnswer.java`, `erupt-cloud/erupt-cloud-server/.../util/NodeBuilds.java`, `.../util/NodeRequestNormalizer.java`, `.../service/NodeDrillService.java`, `.../controller/EruptMicroserviceController.java`, and `erupt-core/.../proxy/AnnotationProcess.java`.

Should the Java node move to v2 as well and make `erupt-cloud-node-lite` thinner still? Leave a note in [GitHub Discussions](https://github.com/erupts/erupt/discussions).
:::

# Erupt Flow Workflow Engine

A general-purpose workflow engine solution with full support for process configuration, process initiation, process approval, and process notifications. Zero frontend code to define process nodes. Combined with a DingTalk-style visual workflow designer, quickly build enterprise-grade workflow systems. Erupt can serve as both a workflow form engine and a workflow configuration platform.

:::tip Commercial Module
**Includes**: Full source code · New versions free forever (update frequency and years of maintenance not guaranteed) · Technical support · Priority Erupt-related support · Reasonable feature requests get priority consideration
**License**: No license key needed · Multi-project reuse allowed · Commercial use allowed
**Limitation**: Redistribution and secondary open-sourcing are prohibited; deliver only the compiled product to clients, not the module source
:::

<a href="https://www.erupt.xyz/?utm_source=docs&utm_medium=banner&utm_campaign=pro#!/pro" target="_blank">
  <img src="/pro/cta-en.svg" width="900" alt="View Erupt Pro pricing and purchase process">
</a>

Officially produced and maintained by the open-source Erupt framework team ([GitHub 3k+ ★](https://github.com/erupts/erupt) · [Gitee 5k+ ★](https://gitee.com/erupt/erupt)). Private deployment; data stays on-premises; compliance-friendly.

Demo: [https://demo.erupt.xyz](https://demo.erupt.xyz) &nbsp; Username: `flow` Password: `flow`

:::info Documentation
[Quick Start](/en/modules/pro/erupt-flow/quick-start) · [Approval Forms](/en/modules/pro/erupt-flow/approval-form) · [Workflow Development](/en/modules/pro/erupt-flow/development) · [Custom Extensions](/en/modules/pro/erupt-flow/custom-node) · [Flow Printing](/en/modules/pro/erupt-flow/print) · [Database Design](/en/modules/pro/erupt-flow/database)
:::

---

<img src="/flow/ui1.png" width="900">

<img src="/flow/ui2.png" width="900">

<img src="/flow/ui3.png" width="900">

<img src="/flow/ui4.png" width="900">

Initiated process data dynamically associated with an Erupt class:

<img src="/flow/data.png" width="900">

Initiating a process:

<img src="/flow/start.png" width="900">

Custom printing (see [Flow Printing](/en/modules/pro/erupt-flow/print)):

<img src="/flow/print.png" width="900">

## Drag-and-Drop Form Design with erupt-designer

erupt-flow supports two ways to define workflow forms:

| Approach | Description | Best For |
|----------|-------------|----------|
| **Annotation-driven** (default) | Declare fields in Java entity classes via `@EruptField`; the framework auto-renders them as approval forms | Dev teams, fields with complex logic |
| **Visual designer** (with [erupt-designer](/en/modules/erupt-designer)) | Drag and drop components on a visual canvas to configure fields — no Java code required | Business users maintaining forms independently, rapid iteration |

Once erupt-designer is integrated, the workflow configuration step includes a visual form design interface. Drag in text inputs, dropdowns, date pickers, attachments, and more — preview in real time, publish to go live. Both approaches can be combined: define technical fields via annotations and let business users manage domain-specific fields through the designer.

For what each approach can and cannot do, how to mix them, and how to migrate a designed form to annotations, see [Approval Forms →](/en/modules/pro/erupt-flow/approval-form)

## Why Not Use Camunda / Flowable / DingTalk / Feishu Approvals?

| Dimension | Camunda / Flowable | DingTalk / Feishu Approvals | Custom | **Erupt Flow** |
| --- | --- | --- | --- | --- |
| Learning Curve | Steep (BPMN 2.0 standard + engine concepts) | Low | Low | **Low (annotations = process)** |
| UI Effort | High (designer + forms + approval UI all custom-built) | 0 (but fully locked in) | High | **0 (built-in designer + approval center)** |
| Data Ownership | Private deployment | SaaS; data on third-party servers | Private | **Private deployment; data stays on-premises** |
| Business System Integration | Medium (bridge required) | Low (SDK integration is complex) | High | **Native (same Erupt annotation system)** |
| Custom Nodes / Buttons | Medium (engine extension required) | Not supported | Free | **Annotations + handler; a few lines of code** |
| Suitable Industries | Large enterprises | SME general approvals | All | **Government / Finance / Manufacturing / Healthcare and other compliance-heavy sectors** |
| Total Investment | 1–3 months | 0 cost but vendor-locked | 2+ months | **Half a day to integrate; live within days** |

## Use Cases

- Government / Enterprise OA: Leave requests, reimbursements, seal usage, vehicle usage
- Financial Institutions: Credit approval, risk control review, compliance verification
- Manufacturing: Material procurement, quality anomalies, change control
- Healthcare: Drug procurement, clinical trial processes, medical incident reporting
- General: Contract signing, hiring approval, asset checkout

## FAQ

**Q1 · What is the difference from the open-source Erupt?**
Open-source Erupt provides basic CRUD and form capabilities. erupt-flow is a commercial module that adds a workflow engine, visual workflow designer, approval center UI, gateway and countersign, and other complete workflow capabilities — this is not included in the open-source version and will not be open-sourced in the future.

**Q2 · How is it delivered?**
After payment, provide your GitHub username. The author will add you as a collaborator to the private repository `erupt-io/erupt-flow`. You can clone the source code directly, compile locally, and reference as needed. See [Quick Start](/en/modules/pro/erupt-flow/quick-start) for integration steps.

**Q3 · Do I need to pay again for future version upgrades?**
No. New versions of a purchased module are free forever, at no extra charge; update frequency and years of maintenance are not guaranteed. Run `git pull` in the private repository to get a new version.

**Q4 · What about project count / commercial use / reselling?**
- **Multi-project reuse allowed**: Use it in any number of internal projects, and in any number of projects you build for clients. Deliver only the compiled product, not the module source; a client who needs the source buys their own license
- **Commercial use allowed**: Can be used in commercial products (including selling your finished product, but you may not sell the erupt-flow source code itself)
- **Reselling**: Redistribution and secondary open-sourcing are prohibited; company name or entity changes can apply for license migration

**Q5 · Trial / Refunds?**
The [online demo](https://demo.erupt.xyz) has all features available (username `flow` / password `flow`). We recommend fully exploring it first. No refunds once repository access is granted, except for quality issues or where the law provides otherwise.

---

For questions not listed above, visit the [pricing & purchase page](https://www.erupt.xyz/#!/pro) to contact the author.

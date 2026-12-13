---
title: "EruptSiteSettingStore × PlatformOnly × SiteReadOnlyGate：站点设置里，空着也是一个值"
description: "后台的「站点设置」通常是一张表：存什么，站点就是什么。Erupt 的站点设置是一份补丁：42 个设置项存成一个 JSON 文档，只下发填过的键，叠在 app.js 与平台设置之上；只读模式与维护模式不靠前端配合，分别挂在两个已有的 SPI 上。本期拆这三层叠加，以及它的代价。"
outline: deep
---

# 第 31 期 · 空着也是一个值

> 后台的「站点设置」页通常被当成事实来源：表里存什么，站点就是什么。Erupt 这两周落地的站点设置反过来——**它不拥有配置，只是一份补丁**：管理员没填的键根本不下发，`app.js` 里的值原样保留；租户没填的键沿用平台的。于是表单里最常见的状态"空着"有了确定的含义：**我不表态，听下一层的**。为了让它成立，这张表单上没有一个 `boolean`。
>
> _发布于 2026-11-25 · 阅读 ~9 min_

<div class="topic-mp-qr">
  <img src="/contact/mp-weixin.jpg" alt="Erupt 微信公众号" />
  <div class="topic-mp-qr__body">
    <div class="topic-mp-qr__tag">WeChat · 公众号</div>
    <div class="topic-mp-qr__title">扫码关注 Erupt 公众号</div>
    <p class="topic-mp-qr__desc">每期专题首发于此，另有版本动态、源码解读、社区精选案例。</p>
  </div>
</div>

[[toc]]

## 一、为什么写这篇

改站点标题、换 Logo、给登录页挂一条公告、临时把全站切成只读——这些事在 Erupt 里以前要改 `resources/public/app.js` 再发版。国内后台框架的常见解法是一张设置表：

- **若依 RuoYi / JeecgBoot 系**：后台里一张参数表，一行一个键值，站点名称、开关之类的项各占一行。
- **钉钉宜搭 / 简道云**：企业的品牌与外观在管理后台里配置，叠在平台默认值之上。

这些产品的内部实现我们没有看到，不做结论。我们能说的是"设置表即事实"这条路的固有问题：**表一旦存在，它和部署文件里的同名配置谁说了算？** 常见的结局是表赢，于是表必须是全量的——每个键都得有一行，新增一个设置项要补数据、补默认值，多租户时再乘以租户数。

所以这一期的命题是：

> **站点设置不该是全量的。它只记录"有人明确改过的那几项"，其余的沿用下一层——空着也是一个值。**

主仓 5 次提交（`751db1b8e` → `64449060a`，11-19 至 11-23）把它做进了 `erupt-upms`。

:::info 版本说明
本期源码在主仓 `develop` 分支，**2.4.0 不包含**，随下一个版本发布。
:::

## 二、两种范式

| | 设置表即事实 | 设置是补丁（Erupt） |
|---|---|---|
| 没填的项 | 需要一个默认值，写在表里或代码里 | 不下发，沿用下一层 |
| 与部署文件的关系 | 表覆盖文件，或两者互不相识 | `app.js` 是底，设置逐键叠在上面 |
| 新增一个设置项 | 加列或加行，补默认值 | 加一个字段，不动表结构 |
| 开关的类型 | `boolean`：开 / 关 | 三态：开 / 关 / 不表态 |
| 多租户 | 每个租户一套全量 | 每个租户只存自己改过的，其余沿用平台 |
| 平台强制项 | 另做一套权限或另一张表 | 字段上已有的渲染条件兼作标记 |

叠加一共三层，后者覆盖前者：`app.js` → 平台设置 → 租户设置。

## 三、一组可数的事实

- `xyz.erupt.upms.model.EruptSiteSetting`：**50 个 `@EruptField`**，其中 8 个是分组标题（`EditType.DIVIDE`），**42 个设置项**；
- 这 42 项在数据库里是 **0 个列**：`xyz.erupt.upms.model.EruptSiteSettingStore` 只有 `tenantId` 和一个 JSON 列 `settings`，表 `e_upms_site_setting` 每个租户一行；
- 表单上 **0 个 `boolean`**：所有开关都是 `String`，取值 `on` / `off` 或留空；
- **3 个字段**只归平台（维护模式的标题、开关、提示语），由 `xyz.erupt.upms.handler.PlatformOnly` 标记；
- 缓存窗口 **30 秒**（`CACHE_MILLIS = 30_000`），按租户分别缓存；
- 测试 `SiteSettingTest` 332 行、10 个用例，第一个就叫 `onlyFilledKeysAreDelivered`。

## 四、补丁：只下发填过的键

设置随 `GET /erupt-api/erupt-app` 在登录前下发。`EruptUPMSController#eruptApp` 里只多了一行 `app.setSite(eruptSiteSettingService.siteConfig())`，前端 `startup.service.ts` 拿到后调用 `WindowModel.applySite(eruptAppProp.site)` 叠到 `window.eruptSiteConfig` 上。

关键在渲染这份补丁的两个小方法（`xyz.erupt.upms.service.EruptSiteSettingService`）：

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

前端收到的是 `true` / `false`，但存储里是 `"on"` / `"off"` / 空。差的那一态就是"不下发"：

```java
flag(config, "copyright", setting.getCopyright(), "show", "hide");
flag(theme, "compact", setting.getCompact(), "on", "off");
```

如果 `copyright` 是 `boolean`，表单一保存它就必然是 `true` 或 `false`，`app.js` 里写的那个值从此失效——而管理员可能只是来改个标题。测试里对应的断言是 `assertFalse(site.containsKey("logoText"), "a blank field keeps the app.js value")`。

存储同理。`EruptSiteSetting` 是表单不是实体，类注释写的是 "a new setting is a field here and nothing else — no column, no DDL"。保存时整张表单经 Gson 序列化成一个文档，去掉 id 与审计字段；引用的首页菜单只留 id。这 5 次提交里设置项从 10 个长到 42 个，表结构只在最后一次变过一回——从"每项一列"换成文档，之后不必再变。

表单本身没有专门的页面代码：菜单注册是 `MetaMenu.createEruptClassMenu(EruptSiteSetting.class, manager, 60, MenuTypeEnum.FORM)`，读写走 `xyz.erupt.annotation.fun.DataProxy` 的 `formViewBehavior` 与 `formSave`，`beforeAdd` 直接抛异常——它是一个文档上的表单，不是一张可以加行的表。

## 五、叠加：租户盖在平台上，按字段

多租户下，每个会话拿到的是"平台设置，被本租户填过的字段逐个覆盖"之后的结果：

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

三条分支，三种语义：

1. **平台专属字段永远取平台的。**`PLATFORM_ONLY` 不是另写的一份名单，而是从注解里反射出来的：凡是 `@Edit(ifRender = @ExprBool(exprHandler = PlatformOnly.class))` 的字段都算。`PlatformOnly` 本来只负责"租户会话里不渲染这个字段"；同一个声明在 `save` 里被用来从租户的文档中剔除这些键，在 `overlay` 里被用来无视租户的值。**看不见、存不进、盖不了，是一处声明。**
2. **列表是相加，不是覆盖。**链接（`links`）是 `List`，平台的在前、租户的在后。测试断言是 `List.of("Help", "Desk")`：平台的帮助文档入口不会因为租户加了一个工单入口而消失。
3. **其余字段：填了用自己的，没填用平台的。**`filled` 对字符串判非空白、对集合判非空。`locales`、`hiddenTools` 是 `Set`，走的是这一支——租户选了就整体替换。

谁来区分租户？不是这段代码。`EruptSiteSettingStore.tenantId` 上是 Hibernate 的 `@TenantId`，查询自动收窄到会话的租户、插入自动盖章，所以 `read` 里是一句不带条件的 `eruptDao.lambdaQuery(em, EruptSiteSettingStore.class).one()`。

:::tip 反直觉的小结
"空 = 沿用下一层"带来一个副作用：**"我要关掉上一层开的东西"必须是一个显式的值**。全站灰度滤镜 `pageFilter` 因此有三个选项而不是两个：`grayscale`、`contrast`，以及 `none`——源码注释写的是 `"none" lets a tenant lift the platform's`。留空表示跟随平台，选 `none` 才是明确不要。三态不是多出来的复杂度，是分层配置里少不掉的那一态。
:::

### 两个不下发的开关

并非所有设置都该交给前端执行。只读模式与维护模式是服务端的事，它们各自挂在一个已有的扩展点上，没有新造机制。

**只读模式**是[第 29 期](/zh/topics/modify-gate-approval)那个 3 方法接口的第二个实现：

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

（省略了注入的 `EruptSiteSettingService` 字段，以及同样返回 `refusal()` 的 `add`、`delete`。）排在最前是有理由的，类注释："a change is not sent into an approval it could not be applied from"——只读期间不该再发起一张注定落不了表的审批单。`readOnly` 字段不随 `/erupt-app` 下发，前端不知道也不需要知道。平台打开对所有租户生效；租户可以打开自己的，但关不掉平台的。

**维护模式**挂在同样于这两周进主仓的 `xyz.erupt.upms.spi.LoginPolicy` 上（`332dd31b6`）。`MaintenanceLoginPolicy#beforeIssueToken` 在签发 token 前拦住非管理员，密码、MFA、单点登录三条路径都经过它；已登录的会话由 `EruptSecurityInterceptor` 在下一次请求时登出并返回 401。

那管理员怎么把只读模式关掉？站点设置是表单视图，保存走 `formSave`，不经过任何闸。

## 六、跟若依 / JeecgBoot / 宜搭怎么比？

我们没有逐项实测这些产品。左列是**选型时值得问的问题**，以各自官方文档为准。

| 维度 | 国内对位平台：选型时该问 | Erupt |
|---|---|---|
| 设置与部署文件 | 若依「参数设置」、JeecgBoot：表里的值和配置文件里的同名项谁优先？没配的项回落到哪里？ | `app.js` 为底，只有填过的键被覆盖 |
| 新增一个设置项 | 要不要加列、加初始化数据？关闭自动建表的环境怎么升级？ | 加一个字段；存储是一个 JSON 文档，无 DDL |
| 开关的"未设置" | 开关是两态还是三态？保存表单会不会把没动过的开关一并定死？ | `on` / `off` / 空，空不下发 |
| 平台与租户 | 宜搭、简道云：企业级品牌设置与平台默认值如何合并？按整份还是按字段？ | 按字段叠加，链接相加，3 个字段只归平台 |
| 只读 / 维护 | 是前端隐藏按钮，还是服务端拒绝写入？绕过界面的请求呢？ | `EruptModifyGate` 与 `LoginPolicy` 在服务端拒绝 |
| 多实例生效 | 改完多久生效？靠广播、轮询还是重启？ | 本节点立即，其余节点 30 秒内 |

### 代价与边界

- **还没随版本发布**，见文首说明。
- **补丁不能把值"清空"。**`app.js` 里配了页脚文字，想在设置页把它变成空——做不到，空就是沿用。只有像 `pageFilter` 这样专门留了 `none` 的项才能显式取消。
- **其他节点最长滞后 30 秒。**保存只清本节点的缓存，没有广播；维护模式和只读模式也在这个窗口里。
- **只读模式只守三个入口。**它是一个 `EruptModifyGate`，而闸只接在 `EruptModifyController` 的新增、修改、删除上；第 29 期说过的导入、单元格编辑等路径不经过闸，只读模式下同样不经过。
- **JSON 文档没有列级约束。**类型与取值靠表单注解和 `EruptSiteSettingDataProxy#check` 把关（默认语言必须在可选语言里，链接只收 `http(s)`、站内路径，以及 `mailto:` / `tel:`）；直接改库写进去的值没人拦。
- **`app.js` 不会消失。**地图厂商、域名、路由回调等不在这张表单里，类注释说得直接："A supplement to app.js, not a replacement"。

## 七、5 分钟上手

从空项目到能访问的 admin 页面，完整流程已经独立成一篇：

**→ [快速部署 / Quick Start](/guide/quick-start)**

站点设置随 `erupt-upms` 引入，不需要额外依赖或 yaml。版本发布后，以管理员登录即可在菜单里看到「站点设置」表单：只填想改的项，其余留空。想确认下发了什么，直接看 `GET /erupt-api/erupt-app` 响应里的 `site` 字段——没填的键不会出现在里面。`app.js` 各项的含义见 [前端配置（app.js）](/zh/guide/config-frontend)。

想给自己的系统加一个"全站冻结"之类的开关，照 §五 的写法实现 `xyz.erupt.core.service.EruptModifyGate` 并注册为 Spring Bean 即可。

## 八、下一期预告

先认一笔账：「批量修改」这个预告已经在本栏目连续出现了多期，一直没有兑现。我们不再给它许期——它仍在选题池里，写出来的那一期会直接是它。

下一期更可能接着本期的另一半讲。维护模式用到的 `LoginPolicy` 有 4 个方法，紧随其后进主仓的还有 `xyz.erupt.upms.spi.UpmsSettingsOverride`：7 个默认返回 `null` 的方法，让会话时长、登录锁定、验证码阈值、MFA 开关在运行时被覆盖——**又是"返回 null 表示听配置文件的"**。登录链路上的策略为什么不该写进 `LoginProxy`，下期细说。

---

:::info 参与讨论
本期涉及的源码：主仓 `erupt-upms/.../upms/model/EruptSiteSetting.java`、`.../upms/model/EruptSiteSettingStore.java`、`.../upms/model/EruptSiteLink.java`、`.../upms/model/data_proxy/EruptSiteSettingDataProxy.java`、`.../upms/service/EruptSiteSettingService.java`、`.../upms/service/SiteReadOnlyGate.java`、`.../upms/service/MaintenanceLoginPolicy.java`、`.../upms/handler/PlatformOnly.java`、`.../upms/spi/LoginPolicy.java`，以及 `erupt-test/.../upms/SiteSettingTest.java`。

补丁语义下"清空一个值"该怎么表达——每个字段配一个显式的"无"，还是统一给一个"重置为空"的标记，欢迎到 [GitHub Discussions](https://github.com/erupts/erupt/discussions) 留贴。
:::

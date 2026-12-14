# 前端配置（app.js）

:::info 参数配置分为四篇
Erupt 的配置分两处：**后端**写在 `application.yml`，**前端**写在 `resources/public/` 下的静态文件。所有配置项均可选，按需配置即可。

- [后端配置（application.yml）](/zh/guide/configuration)：`erupt-app`、`erupt`、`erupt.upms`、`erupt.redis-session`、`erupt.telemetry`
- [前端配置（app.js）](/zh/guide/config-frontend)：站点信息、Logo、外观默认值、PWA、路由与生命周期回调
- [前端样式（app.css）](/zh/guide/config-style)：覆盖或补充界面样式
- [自定义首页（home.html）](/zh/guide/config-home)：替换登录后的欢迎页
:::

## 推荐：在站点设置中可视化调整

> 2.5.0+

标题、Logo、登录页、外观、语言、导航、水印这些常用项，**优先在 系统管理 → [站点设置](/zh/modules/erupt-upms/site-setting) 中可视化修改**：所见即所得，保存即生效，不用改文件、不用重新打包或重启。

1. 以管理员身份登录，打开 **系统管理 → 站点设置**；
2. 按分区（品牌 → 登录页 → 外观 → 语言 → 导航 → 只读模式 → 维护 → 水印）只填想改的项，其余留空；
3. 点击 **保存**，刷新页面即可看到效果（集群中的其他节点 30 秒内跟上）。

### 品牌

站点标题、描述、Logo 文字，顶栏 / 折叠 / 登录页 Logo，网站图标与 PWA 应用图标，直接上传图片即可。

![站点设置 - 品牌](/upms/site-setting.png)

### 登录页

登录页布局、背景图、登录公告（可设时间窗口）、注册页与隐私政策 / 用户协议链接。

![站点设置 - 登录页](/upms/site-setting-login.png)

### 外观

主题色、顶栏颜色、皮肤、明暗模式、页面滤镜、表单打开方式、紧凑模式；打开「锁定外观」可让全员界面一致。

![站点设置 - 外观](/upms/site-setting-appearance.png)

### 导航

默认首页、菜单模式、菜单分组标题、多标签页、隐藏的顶栏按钮，以及顶栏 / 头像菜单 / 登录页底部的自定义链接。

![站点设置 - 导航](/upms/site-setting-navigation.png)

每一项的完整说明见 [站点设置](/zh/modules/erupt-upms/site-setting)。

### 常用需求对照

| 想改什么 | 站点设置分区 | 对应 app.js 键 |
| --- | --- | --- |
| 标题、描述、Logo 文字 | 品牌 | `title`、`desc`、`logoText` |
| 顶栏 / 折叠 / 登录页 Logo、网站图标、PWA 图标 | 品牌 | `logoPath`、`logoFoldPath`、`loginLogoPath`、`faviconPath`、`pwa.icon` |
| 版权行显示 / 隐藏、页脚文字 | 品牌 | `copyright` |
| 登录页布局、背景图、注册页 | 登录页 | `theme.loginLayout`、`theme.loginBackground`、`registerPage` |
| 主题色、顶栏色、皮肤、明暗、紧凑、表单打开方式、锁定外观 | 外观 | `theme.primaryColor`、`headerColor`、`skin`、`dark`、`compact`、`formPanelMode`、`customizable` |
| 菜单模式、菜单分组标题、多标签页 | 导航 | `theme.menuMode`、`theme.menuGroups`、`tabReuse` |
| 默认语言、可选语言、水印 | 语言 / 水印 | —（覆盖 `application.yml` 中的 `erupt-app.*`） |

**优先级**：站点设置中填了值的项覆盖 `app.js` 的同名键；留空的项沿用 `app.js`。

## 仍需 app.js 的配置

站点设置不覆盖接口地址、地图、函数类配置（自定义按钮、回调）等，这些仍写在 `app.js` 中。文件需手动创建，位置：`/resources/public/app.js`。不需要下面任何一项的项目，可以不创建该文件。

```javascript
window.eruptSiteConfig = {
    // erupt接口地址，在前后端分离时指定
    domain: "",
    // 附件地址。2.3.0 起留空时自动取后端注册的 AttachmentProxy（如 erupt-data-s3）下发的地址，只在需要显式覆盖时填写
    fileDomain: "",
    // 自定义版权内容，1.12.8及以上版本支持
    copyrightTxt: function() {
      return "版权信息xxxx"
    },
    // 地图厂商，供 EditType.MAP 字段与地图视图使用，v2.4.0+
    // provider："amap"（高德）| "baidu" | "tencent" | "tianditu"（天地图）| "google" | "osm"（OpenStreetMap，无需 key）
    // 厂商 SDK 在运行时按需从其 CDN 加载，前端不打包任何地图代码
    map: {
        provider: "amap",
        key: "xxxx",                       // 厂商 key；osm 不需要
        securityJsCode: "xxxxx",           // 仅 amap：与 key 配对的安全密钥
        // mapId: "DEMO_MAP_ID",           // 仅 google：高级标记所需的 map ID
        // darkStyleId: "",                // baidu / tencent：厂商控制台的自定义样式 id，深色模式下使用
        // tileUrl: "",                    // 仅 osm：替换 OpenStreetMap 的 XYZ 瓦片地址模板
        // center: {lng: 116.4, lat: 39.9}, // 空地图打开时的中心点，各厂商各有默认值
    },
    // 旧写法：顶层 amapKey / amapSecurityJsCode 仍然有效，等价于 map.provider = "amap"；map 中显式写的键优先
    // amapKey: "xxxx",
    // amapSecurityJsCode: "xxxxx",
    // PWA 图标右键菜单，v2.3.0+（图标本身在站点设置中上传）
    pwa: {
        // shortcuts: [{name: "首页", url: "./#/"}], // 支持 hash 路由；可带 icon / description
    },
    theme: {
        // 仅 workspace 皮肤：导航框架配色预设，不设则从主题色推导，v2.3.0+
        //   浅色："mist" | "sky" | "azure" | "salt" | "gray" | "mint" | "mint-chip" | "lime" | "citrus" | "banana" | "brass" | "almond" | "peach"
        //        | "dawn" | "blush" | "raspberry" | "mauve" | "lilac" | "lavender-mint"
        //   深色："deep-sea" | "lagoon" | "indigo" | "slate" | "starry" | "teal" | "jade" | "pine" | "clementine" | "wine" | "aubergine" | "plum" | "graphite"
        // workspaceFrame: "sky",
    },
    // 触碰用户头像后的菜单，1.12.21及以上版本支持（纯链接可在站点设置「导航 → 链接」中配置）
    userTools: [{
        text: "自定义用户工具栏",
        icon: "fa fa-snowflake-o",
        click: function (event) {
            alert("On Click")
        }
    }],
    // 自定义导航栏按钮，配置后将会出现在页面右上角（纯链接可在站点设置「导航 → 链接」中配置）
    r_tools: [{
        icon: "fa-eercast",
        render: () => {
          return `<h2>自定义渲染</h2>`
        },
        mobileHidden: false,
        click: function (event) {
            alert("Function button");
        }
    }],
};

// 路由回调函数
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

// erupt生命周期函数
window.eruptEvent = {
    startup: function () { },
    login: function(user){
      window.notify.success("Tip", "login success")
    },
    logout: function(user){ }
}
```

## 在 app.js 中写默认值（可选）

站点设置能改的项，也可以写在 `app.js` 中作为随代码发布的默认值——例如多套环境要保持一致、或希望配置进入版本管理。站点设置中留空的项按这里的值生效，填了值的项以站点设置为准。

```javascript
window.eruptSiteConfig = {
    // 标题
    title: "Erupt",
    // 描述
    desc: "通用数据管理框架",
    // 是否展示版权信息
    copyright: true,
    // 是否默认开启多标签页路由复用，v2.2.0+（用户在设置抽屉中的选择优先）
    tabReuse: false,
    // Logo：不写该键则使用默认（内置 erupt 标志），设为 null 或 '' 则该位置不显示任何 logo，v2.3.0+ 起三个键规则一致
    // logoPath: "erupt.svg",      // 展开状态顶栏 logo（默认：内置 erupt 标志）
    // logoFoldPath: null,         // 菜单折叠后的 logo，1.12.21+（默认：跟随 logoPath；未配置 logo 时显示站点名首字母方块）
    // loginLogoPath: null,        // 登录页 logo（默认：跟随 logoPath）
    // logo文字
    logoText: "erupt",
    // 注册页地址
    registerPage: "",
    // 浏览器标签图标，支持 ico / png / svg，默认 favicon.ico，v2.3.0+
    // faviconPath: "https://docs.erupt.xyz/icon.svg",
    // 安装为桌面应用（PWA），v2.3.0+。应用名、描述与颜色取自 logoText / title / desc 与顶栏
    pwa: {
        // icon: "assets/pwa-icon.svg",             // svg，或 512px 以上的 png / jpg / webp
    },
    // 外观默认值。每一项都只在用户没有在「页面配置」抽屉里做过选择时生效，
    // 用户选过后以浏览器中记住的选择为准
    theme: {
        // 是否允许用户自行修改品牌外观（主题色、顶栏色、皮肤、导航配色、菜单模式），v2.3.0+
        // false 时隐藏这些控件、清除用户已保存的选择并强制使用此处配置；浅色 / 深色与紧凑模式不受影响
        customizable: true,
        // 主题色，2.2.0 起默认值为 rgb(22, 119, 255)
        primaryColor: "rgb(22, 119, 255)",
        // 顶栏颜色："primary" 跟随主题色，或任意 CSS 颜色
        headerColor: "primary",
        // 明暗模式：false | true | "auto"（跟随系统）
        dark: false,
        // 紧凑模式
        compact: false,
        // 主题风格："default" | "brutalist" | "liquid-glass"
        //   | "workspace"（工作台外壳：品牌色框架 + 圆角内容卡片，v2.3.0+）| "classic"（Ant Design Pro：深蓝侧栏 + 白色顶栏，v2.3.0+）
        //   | "terminal"（荧光控制台：黑色画布、等宽字体、单一荧光色，v2.4.0+；2.5.0 起只有深色）
        //   | "polaris"（Shopify 后台：近黑顶栏、灰色工作台、墨色斜面按钮，v2.5.0+）| "neon"（科幻控制台：深空外壳、玻璃面板、霓虹辉光，只有深色，v2.5.0+）
        //   "material" 已在 2.5.0 移除，配置该值按默认皮肤显示
        skin: "default",
        // 菜单模式："normal" 侧栏 | "group" 一级分类作为分组标题（v2.3.0+）| "dual" 双栏侧栏 | "split" 一级分类放到顶栏
        //   | "top" 全部菜单放到顶栏，无侧栏 | "top-split" 一级分类在顶栏、子菜单在第二行，无侧栏（v2.3.0+）
        menuMode: "normal",
        // 侧边栏按模块分组显示分节标题（业务 / AI / 开发工具 / 运维 / 数据源），false 隐藏，v2.4.0+
        menuGroups: true,
        // 记录表单的打开形态："center" 中间弹窗 | "side" 侧边面板 | "full" 全屏，v2.3.0+
        // formPanelMode: "center",
        // 登录页布局："center" 居中卡片 | "cover" 侧边面板 | "wide" 宽卡分栏 | "wallpaper" 壁纸玻璃 | "poster" 品牌满屏，v2.3.0+
        // loginLayout: "center",
        // 登录页背景图，替换所有布局中的默认插画（wallpaper 布局在其上加毛玻璃卡片），v2.3.0+
        // loginBackground: "https://example.com/login-bg.jpg",
    },
};
```

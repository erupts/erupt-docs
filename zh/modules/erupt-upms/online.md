# 在线用户

实时列出当前持有有效 Session 的用户，并支持一键强制下线。

## 数据来源

在线列表不是独立的表，而是**登录日志与 Session 存储的交集**：只有 token 仍存在于 Session 中的登录记录才会出现。Session 存于本地内存或 Redis（`erupt.redis-session`，见[参数配置](/zh/guide/configuration)），两种模式下均可用。用户主动退出、Session 过期或被强制下线后即从列表消失。

## 列表字段

| 字段 | 说明 |
| --- | --- |
| 账号 / 登录时间 | 支持模糊搜索与按时间范围筛选 |
| IP 地址 / IP 来源 | 来源解析为「国家 \| 省份 \| 城市 \| 运营商」，离线库解析，无网络依赖 |
| 操作系统 / 浏览器 / 设备类型 | 由 User-Agent 解析 |

![在线用户](/upms/online-user.png)

列表只读且支持导出。

## 强制下线

行操作**强制下线**会删除该 token 对应的全部 Session 键，用户下一次请求即被判定为未登录并跳回登录页。典型场景：

- 发现异常地区 / 设备登录，先踢下线再处理账号。
- 修改了某人的角色权限，要求立即生效。
- 锁定账号后清理其存量会话。同一账号允许多端登录，每个端一条记录，可分别处理。

## 在代码中下线用户 <Badge type="tip" text="v2.5.0+" />

`EruptTokenService.logoutUser(Long uid)` 注销某个用户**全部**在线的 Session，返回注销的数量。它按 Session 中保存的用户 id 查找（id 跨租户唯一，账号不是），适合在用户能访问的范围被收窄时调用——例如收回了某个角色：菜单权限在登录时缓存，不下线的话旧会话会一直保留原来的菜单。

```java
@Resource
private EruptTokenService eruptTokenService;

public void revokeRole(Long uid, Long roleId) {
    // ... 从用户上移除角色
    eruptTokenService.logoutUser(uid);
}
```

:::info 用户被删除后的会话
Token 的有效期可能比用户本身更长：用户被删除，或在持久化 Session（Redis）下重建了数据库。2.5.0 起这类 Token 的下一次请求会被注销并返回 **401**，前端随即回到登录页；以前这类请求会以 500 报错，页面卡住无法回到登录。
:::

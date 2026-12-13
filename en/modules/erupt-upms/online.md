# Online Users

Lists every user holding a live session right now, with one-click forced logout.

## Where the Data Comes From

The list is not a separate table. It is **the intersection of the login log and the session store**: a login record appears only while its token still exists in the session. Sessions live in local memory or Redis (`erupt.redis-session`, see [Configuration](/en/guide/configuration)) and both modes work. A user disappears after logging out, after session expiry, or after being forced out.

## Columns

| Column | Description |
| --- | --- |
| Account / Login Time | Fuzzy search and time range filter |
| IP Address / IP Source | Resolved to "Country \| Province \| City \| ISP" from an offline database, no network needed |
| OS / Browser / Device Type | Parsed from the User-Agent |

![Online users](/upms/online-user.png)

The list is read-only and exportable.

## Force Logout

The **Force Logout** row operation deletes every session key for that token. The user's next request is treated as unauthenticated and redirected to the login page. Typical uses:

- A login from an unexpected region or device: kick it first, then deal with the account.
- You changed someone's roles and need it to apply right now.
- You locked an account and want its existing sessions gone. One account may be signed in on several devices, each with its own row, so they can be handled separately.

## Signing a User Out from Code <Badge type="tip" text="v2.5.0+" />

`EruptTokenService.logoutUser(Long uid)` ends **every** live session of a user and returns how many it ended. It finds them by the user id each session keeps (ids are unique across tenants, accounts are not). Call it when what a user may reach shrinks behind their back — a role taken away, say: menu permissions are cached at sign-in, so without it the old sessions would keep the old menus.

```java
@Resource
private EruptTokenService eruptTokenService;

public void revokeRole(Long uid, Long roleId) {
    // ... take the role away from the user
    eruptTokenService.logoutUser(uid);
}
```

:::info Sessions of a deleted user
A token can outlive its user: the user was deleted, or the database was rebuilt under a persistent (Redis) session store. Since 2.5.0 the next request with such a token signs it out and is answered with **401**, so the frontend goes back to the login page; before, it failed with a 500 and the page was stuck with no way back to the login.
:::

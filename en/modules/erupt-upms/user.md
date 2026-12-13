# User Management

Manages every account that can log in. The left panel is the organization tree, the right panel the user list. Select an organization to filter.

## Fields

The form is grouped into **Basic Info, Role, Organization, Password and Security**. Organization / Password / Security are collapsible panels, and Security is collapsed by default (the step-by-step form was dropped in 2.3.0):

| Option | Description |
| --- | --- |
| Avatar | Shown as a round thumbnail in the table; not editable in the admin form, users set it themselves through [Profile](#profile-and-lock-screen) in the avatar menu |
| Account | Login name, fixed after creation |
| Full Name / Phone / Email | Profile data; email is format-checked |
| Account Status | Active allows login; Locked rejects it with a message |
| Admin User | A super admin bypasses all menu permissions and data scopes. **Only a super admin can make someone an admin** |
| Home Menu | Menu opened after login; the system home is used when empty |
| Role | Multi-select, menu permissions merge as a union |
| Org / Post | Drive [data visibility](/en/modules/erupt-upms/org-post#data-visibility); an org must be set before a post |
| Responsible Org / Supervising Org | Multi-select, used by erupt-flow to find approvers |
| Password / Confirm Password | Required on add; leave empty on edit to keep the current one |
| Encrypt | Stores the password as a **salted SHA-512 hash**, irreversible. On by default, not recommended to disable |
| Account Expiry | Login is refused after this date, good for contractors and temporary accounts |
| MFA | Table column only, searchable, never editable in the form: granted when the user enrols an authenticator, revoked by the **Reset MFA** row operation, see [Two-Factor Authentication](#two-factor-authentication-mfa) |
| IP Whitelist | One entry per line, checked at login; empty means no check. Accepts single IPv4 / IPv6 addresses as well as CIDR blocks (e.g. `10.0.0.0/8`, `2001:db8::/32`) |

## Login Checks

A login request passes through these checks in order, and stops at the first failure with its reason:

```mermaid
flowchart LR
    A[Account exists?] --> B[Active?] --> C[Not expired?] --> D[IP whitelisted?] --> L[Account + IP not locked?] --> E[Password correct?] --> F[Captcha needed?] --> M[MFA code?] --> G((Logged in))
```

- After `erupt-app.verify-code-count` consecutive failures (default 2) for the same account + IP, the login page shows a captcha.
- After `erupt.upms.login-lock.max-failures` consecutive failures (default 10) for the same account + IP, that pair is locked for `lock-minutes` (default 10). A wrong captcha counts as a failure too, and a locked pair is refused before the captcha is even checked. Set `erupt.upms.login-lock.enable=false` to turn it off, see [Login Lock](#login-lock).
- When the password is right but the account has MFA enabled, `/erupt-api/login` issues no session: it returns a ticket valid for 5 minutes, and the session is created only after `/erupt-api/login-mfa` accepts the ticket together with a 6-digit code.
- Passwords are encrypted in transit by default (`erupt-app.pwd-transfer-encrypt`) and stored as salted SHA-512.
- A successful login is written to the [login log](/en/modules/erupt-upms/log#login-log). Session length is `erupt.upms.expire-time-by-login`.
- All of these are described in [Configuration](/en/guide/configuration). To plug in LDAP / SSO / SMS, implement `LoginProxy` and take over any step, see [Login & Authentication](/en/advanced/auth). Account status, expiry and IP whitelist are enforced for every login path alike (password, SSO, LoginProxy).

## Two-Factor Authentication (MFA) <Badge type="tip" text="v2.3.0+" />

Built on TOTP (RFC 6238), so any authenticator app works: Google Authenticator, Microsoft Authenticator, 1Password and so on. The feature is open for the whole deployment by default (`erupt-app.mfa.enable`, default `true`) but forces nobody to enrol, so existing users are unaffected by the upgrade.

**Enrolling**: avatar menu in the top right → **Two-factor auth**, then follow the three-step dialog:

![Two-factor authentication enrolment dialog](/upms/mfa.png)

1. **Scan**: scan the QR code with the authenticator (rendered in the browser from the `otpauth://` URI, so no image of the secret travels through the server); without a camera, type the text secret shown beside it.
2. **Verify**: enter the 6-digit code the authenticator currently shows to prove the binding works. The secret reaches the database only after this step passes, so an abandoned dialog leaves no half-configured account behind.
3. **Save recovery codes**: 10 recovery codes are generated and shown exactly once; the dialog can only be closed after they were copied or downloaded.

**How login changes**: once the password is accepted, the login card swaps its body for a single code input that submits itself after 6 digits. Either an authenticator code or a recovery code is accepted. Five wrong codes burn the ticket and the user has to start again from the password.

**Recovery codes**: single-use, stored as SHA-256 hashes on the server. A fresh set can be generated from the two-factor dialog (a current code is required). Removing the binding requires both the password and a current code.

**Admin operation**: when a user loses the authenticator, an admin runs the **Reset MFA** row operation in the user list (enabled only for users with MFA on). The binding is cleared, the next login needs only the password, and the user can enrol again. The secret is never shown to the admin, only destroyed. Since 2.5.0 the operation is a permission of its own, see [Reset Password and Reset MFA Permissions](#reset-password-and-reset-mfa-permissions).

:::info
The MFA check sits where every login branch meets, so a login through a custom `LoginProxy` requires the second factor as well. Endpoint details are in [Login & Authentication → Second Step for Two-Factor Accounts](/en/advanced/auth#second-step-for-two-factor-accounts).
:::

## Login Lock <Badge type="tip" text="v2.3.0+" />

Once the same account fails repeatedly from the same IP, that "account + IP" pair is locked for a while and every attempt, right or wrong, is answered with the lock message. The key is account + IP rather than the account alone so that an attacker hammering the account from elsewhere cannot lock the user out of their own machine.

```yaml
erupt:
  upms:
    login-lock:
      enable: true        # off: the captcha stays the only brute-force defence
      max-failures: 10    # consecutive failures for one account + IP
      lock-minutes: 10    # lock duration in minutes; the counter restarts once it lifts
```

A wrong captcha counts like a wrong password, and the password check behind the lock screen goes through the same chain.

## Login Policy (LoginPolicy) <Badge type="tip" text="v2.5.0+" />

`xyz.erupt.upms.spi.LoginPolicy` is the extension point for the security-sensitive moments of an account's life. Unlike `LoginProxy`, of which an application has one (chosen with `@EruptLogin`), **every Spring bean implementing `LoginPolicy` is asked in `@Order`**, and the first non-null refusal wins: the login is turned away, or the new password is rejected.

```java
public interface LoginPolicy {

    // May a login be attempted at all? Runs after the built-in login lock, before the account is looked up;
    // return a translated refusal, or null to let it proceed
    default String beforeLogin(String account, HttpServletRequest request) { return null; }

    // Last gate before a session token is minted, on every path: password, delegated SSO, the MFA ticket exchange.
    // May change the login model (flag resetPwd for an expired password, say) or return a refusal
    default String beforeIssueToken(EruptUser eruptUser, LoginModel loginModel, HttpServletRequest request) { return null; }

    // Is a new password acceptable? Asked on self-service change, admin reset and the new-user form;
    // return a violation message, or null to accept
    default String validateNewPassword(EruptUser eruptUser, String rawPassword) { return null; }

    // After a password change was applied, inside its transaction; supersededPassword / supersededSalt are the
    // stored value and salt of the outgoing password
    default void afterPasswordChange(EruptUser eruptUser, String supersededPassword, String supersededSalt, String newPassword) { }

}
```

A policy refusal is **a verdict, not a credential failure**: it counts toward neither the [login lock](#login-lock) nor the captcha. `beforeLogin` runs in the login endpoint and in [erupt-sso](/en/modules/erupt-sso) alike.

A policy that only lets people sign in during office hours:

```java
@Component
@Order(100)
public class OfficeHoursPolicy implements LoginPolicy {

    @Override
    public String beforeIssueToken(EruptUser user, LoginModel loginModel, HttpServletRequest request) {
        if (Boolean.TRUE.equals(user.getIsAdmin())) return null;
        int hour = LocalTime.now().getHour();
        return hour >= 8 && hour < 20 ? null : "Sign-in is open from 8:00 to 20:00";
    }

}
```

The built-in `MaintenanceLoginPolicy` implements the [maintenance mode of the site settings](/en/modules/erupt-upms/site-setting#maintenance-mode) exactly this way, and the commercial module [erupt-iam](/en/modules/pro/erupt-iam) layers password policies, login risk control, session limits and mandatory MFA through it without touching the login flow itself.

## Profile and Lock Screen <Badge type="tip" text="v2.3.0+" />

**Profile**: avatar menu → **Profile** lets a user change their own avatar and display name; the header updates in place after saving. The endpoint is `POST /erupt-api/profile` (uploads go to `/erupt-api/profile/avatar`; both only need a signed-in session, not the user-management menu). An avatar must be an uploaded path or an absolute `http(s)` URL, in jpg / jpeg / png / gif / webp, at most 2 MB. To review or veto a change, throw from `LoginProxy.beforeUpdateProfile(EruptUser, ProfileBody)`, see [Login & Authentication](/en/advanced/auth). The entry is shown to platform accounts only, never to tenant sessions.

**Lock screen**: **Lock screen** in the avatar menu covers the window while the page stays mounted, and survives a refresh. Unlocking takes the account's password via `POST /erupt-api/verify-pwd`, which reuses the sign-in check (failure counter, login lock and `LoginProxy` included) without issuing a new session. The entry is hidden for tenant sessions.

## Password Reset

The **Reset Password** row operation lets an admin set a new password directly. Users change their own password from the avatar menu in the top right; disable it with `erupt-app.reset-pwd`. With `erupt-app.reset-pwd-prompt` on, users still on the initial password are reminded at every login.

Since 2.3.0, changing a password, whether by the user or through Reset Password, **signs out every other session of that account**; only the session that made the change stays, so whoever held the old password loses access at once.

### Reset Password and Reset MFA Permissions <Badge type="tip" text="v2.5.0+" />

Reset Password and Reset MFA no longer come with the user-management menu. Each is a button menu of its own under **User Management**, granted per role like any other permission:

| Button menu | Menu value | Row operation it controls |
| --- | --- | --- |
| Reset Password | `erupt-user-reset-pwd` | Reset Password |
| Reset MFA | `erupt-user-reset-mfa` | Reset MFA |

A user without the button does not see the row operation, and calling the operation endpoint directly is refused as well. Maintaining users' details and resetting someone else's password or authenticator carry different risks; now they can go to different people.

:::warning Upgrading
After the upgrade both button menus are created by [automatic module menu maintenance](/en/modules/erupt-upms/menu#automatic-module-menu-maintenance), but **existing roles do not get them ticked**. Non-super-admin roles that could reset passwords / MFA through the user-management menu alone need them added in [Role Management](/en/modules/erupt-upms/role); super admins are unaffected.
:::

## Delegated Admins (UpmsAdminScope) <Badge type="tip" text="v2.5.0+" />

By default whoever can open User Management and Role Management manages every user and hands out every role (bounded only by the [strict role-menu policy](/en/modules/erupt-upms/role#strict-role-menu-policy)). Implement the SPI `xyz.erupt.upms.spi.UpmsAdminScope` to narrow an administrator **who is not the super admin** to some organizations and some roles — delegated administration:

```java
public interface UpmsAdminScope {

    // The organizations whose users the administrator manages; name each one, sub-organizations included; null: not narrowed
    Set<Long> orgs(EruptUser admin);

    // The roles the administrator may give or take away; null: not narrowed
    Set<Long> roles(EruptUser admin);

}
```

For example, an organization admin who manages the users of their own organization and may only hand out the roles coded `staff` and `guest`:

```java
@Component
public class OrgAdminScope implements UpmsAdminScope {

    @Resource
    private EruptDao eruptDao;

    @Override
    public Set<Long> orgs(EruptUser admin) {
        return null == admin.getEruptOrg() ? Set.of() : Set.of(admin.getEruptOrg().getId());
    }

    @Override
    public Set<Long> roles(EruptUser admin) {
        return eruptDao.lambdaQuery(EruptRole.class).in(EruptRole::getCode, List.of("staff", "guest"))
                .list().stream().map(EruptRole::getId).collect(Collectors.toSet());
    }

}
```

Once narrowed, upms enforces it here:

| Where | Rule |
| --- | --- |
| User list | Only users whose organization is in reach |
| User form | The organization picker offers only organizations in reach; a new or edited user must land in reach, and a user in reach cannot be moved out; only users in reach can be deleted |
| A user's roles | Only assignable roles can be given or taken away; roles beyond reach are not shown and are kept as stored on save; **nobody changes their own roles** |
| Role list | Only assignable roles |
| A role's member tab | Members can be added or removed only for assignable roles and only from organizations in reach; **a role's menus cannot be changed**, so nobody widens their own reach through a role they hold |

A save beyond reach is refused with "Outside the organizations you manage", "You may not give or take away this role", "You cannot change your own roles" and so on.

- The super admin is never narrowed; with no `UpmsAdminScope` bean, or a bean answering `null`, nothing changes.
- With several beans the reach is their **intersection**.
- A user without an organization is beyond a narrowed administrator's reach.

## Recommendations

- Change the default `erupt / erupt` password right after the first production start, or set `erupt.upms.default-account` / `default-password` up front.
- Enrol every admin account in MFA; give ops and integration accounts an IP whitelist and an expiry date.
- Keep admin accounts to a minimum and do daily work with ordinary roles so the [operation log](/en/modules/erupt-upms/log) stays attributable.

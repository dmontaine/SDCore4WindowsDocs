Title: API access: what a session may do
Subtitle: Reaching the port is not getting in, a session is confined to its account and runs as you, sh and OS.EXECUTE, and client libraries.

This page continues [API access](09-api-access.html).

## Reaching the port is not getting in

A caller must clear two gates, in this order, and SDSYS has a door of its own:

1. **Complete the SCRAM exchange** against a password held for that account —
   so **an account with no password cannot connect at all**.
2. **Be a member of the `sdapi` group** (or of `sdfiles`, for the files-only
   route), which an account joins only when you give it API access:
   `create.account user fred api` or `... both` does that; `ssh` or `none` does
   not.

**SDSYS is admitted from another computer only through a door the
administrator opens.** It is never joined to `sdapi`, because only
`create.account` does that and SDSYS is not created that way, so the ordinary
route is closed to it. Signed in to Windows as SDSYS, the administrator can open
a separate door for chosen addresses with `remote.sdsys api on` *address*, and
shut it again with `remote.sdsys api off`; as delivered it is shut. A session
that comes through it must still complete the SCRAM exchange with SDSYS's own
SD password, the one SD asked SDSYS to set the first time it signed in. The
Administrator Guide's chapter *Remote Administration through the API* says what
opening the door means for security. See
[Accounts](05-account-types.html#sdsys-is-the-only-administrator).

**Failed API logins are written to the audit trail**, with the reason and
the address they came from. The line is written **before** the wait (`PWDELAY`,
three seconds unless you set it) that SD adds to slow down guessing, so a
program that hangs up during the wait is recorded as well. See
[Other hardening](13-hardening.html).

## A session is confined to its own account

| | |
|---|---|
| **Allowed** | everything inside its own account, and the shipped SDSYS files every account needs — messages, `syscom`, the dictionaries. Ordinary programs are unaffected |
| **Not allowed** | opening, renaming, deleting or listing anything else, while the account's `os-on` switch is off (as delivered) |

**A refused `OPEN` takes the `ELSE` branch and `STATUS()` is 3035**, which
means *not permitted* rather than *not found*. That distinction matters when
you are debugging: 3035 is a containment refusal, not a missing file.

**A suspended account is refused here too, and deliberately says nothing
about why.** `modify.account fred suspended` denies the API as well as ssh,
and the message is the one this page already gives for an account that does
not exist and for one you are not granted:

```
User not allowed in requested account
```

**All three answer identically on purpose**, so the API cannot be used to
enumerate which accounts exist or what state they are in. If you are debugging
a client that has suddenly stopped connecting, `list accounts` from SDSYS
is where the answer is — a suspended account shows it in that listing.

### If your data lives outside an account

Name the directory in the **`NETDIRS`** setting in `C:\ProgramData\SD\sd.conf`,
separating several with a semicolon. Nothing else needs changing. An entry that is not an
absolute path, not an existing directory, a drive root, the root of a network share (`\\server\share`), or that overlaps the SD system
directory or any account is ignored and named in the error log when SD starts; the Administrator
Guide's *Configuration: The API, Printing and the Rest* has the rules. `config('NETDIRS')` does
not read it: read the file.

**The account's `os-on` switch lifts this confinement**, for an API session as
for any other: an account that holds it reaches whatever its Windows user may.
**THE PASSWORD FILE, THE PROGRAM CATALOG AND THE ACCOUNT REGISTER CANNOT BE
ADDED TO `NETDIRS`**, so that setting never opens them to an API session.

## An API session runs as you

**Records an API session creates are owned by the account that logged in**,
and the session reaches files with your access rather than the service's. If
your account may not read something, the API session may not read it either.

**If your identity cannot be taken on, the login is refused** rather than
continued with the service's identity. A session that believes it is you while
holding the service's rights is worse than one that never started.

**There is an alarm for the condition returning.** If a session ever believes
it is you while Windows says it is not, SD's error log gets:

```
API IDENTITY LOST at record write - session believes it is ...
```

Nothing is written when the two agree, so **a healthy session is silent** and
you should never see this. It refuses and slows nothing; it exists so the
condition cannot go unnoticed.

## `sh` and `OS.EXECUTE` over the API

**They follow the account's switches, the same as anywhere else.** The
per-account switches `sh-on` and `os-on` are read when a session enters its
account, and by the API server when it enters the account for an API session,
so an account that holds `sh-on` has the `sh` verb over the API, one that holds
`os-on` has `OS.EXECUTE`, and a new account has neither. **That puts a shell
behind the account's API credential, reachable from wherever the API port
is**: weigh it before you turn either on for an account that also has the
`api` route. (SDSYS holds no `sh-on` or `os-on` switch: it is the
administrator, and a session that is admitted as SDSYS, through the local door
or the door `remote.sdsys api on` opens, has both gates open.) An API session runs with the signed-in user's own rights,
never as the service's LocalSystem account. `SDCLIENT` in `sd.conf` is the
further control, if you want one: non-zero disables file access outright for an
API session, and `2` additionally refuses any subroutine not compiled as
callable from a client. It defaults to `0` — see the *Administrator* set's
*Configuration* chapter. One limit is Windows': a process started the way an
API login starts one cannot launch anything that needs a desktop, which
includes PowerShell (see [Differences from W1.0-0](01b-differences-from-w1-0-0.html)).

## Client libraries

| | |
|---|---|
| 64-bit | `sdclilib.dll` (and `sdclient.dll`) |
| 32-bit | none; a 32-bit application must be rebuilt as 64-bit |

**The library must speak SCRAM.** A client library that sends the password in clear
is refused by the server — check which one your application is actually
loading.

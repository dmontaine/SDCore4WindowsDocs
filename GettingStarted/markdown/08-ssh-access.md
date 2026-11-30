Title: ssh access
Subtitle: How people reach SD on this machine, why it is ssh, and the one thing it costs you.

**Accounts SD creates cannot log in to Windows at this machine.** They are
denied the physical console and Remote Desktop, deliberately and by group
membership. Local terminal access belongs to SDSYS alone.

**They reach SD over ssh, or through an API client, or both.** Which of those
an account may use is chosen when it is created — see
[Per-account control](#per-account-control) below. This page covers the ssh
route; [API access](09-api-access.html) covers the other.

This has no equivalent in OpenQM or in SD Core for Linux, and it shapes almost
everything else about running SD Core on Windows.

## The rule, and the one exception

| | `create.account user x` |
|---|---|
| Windows group | standard user |
| Administers SD | no — only SDSYS does, and SDSYS is not created this way |
| Local console / Remote Desktop | **denied** |
| ssh | if granted (a new account has no route until you name one — see [Per-account control](#per-account-control)) |
| API | if granted |

**Every account `create.account` makes is denied the console — there is no
exception.** **Local console access belongs to SDSYS alone**, a single Windows account
the installer makes, never `create.account`.

**"Denied the console" is about logging in to Windows, not about reaching
sd.** An account with `api` and no `ssh` is a perfectly normal thing to
create — a person using a custom GUI client that talks to SD does not need a
terminal session at all.

**Multi-user access over remote Desktop is not supported.** This is not an
oversight and not a gap to be filled later. One Windows setting covers Remote
Desktop and the physical keyboard together, so an account allowed to use RDP
could also walk up to the machine and log in — which is not the intention.

**The rule holds without exception:** nobody `create.account` makes
can log in to Windows at this machine, full stop. **SD accounts reach the
machine over ssh or through an API client**, and administration happens only
as SDSYS, at the console.

If you want multi-user Remote Desktop, you want Windows Server and RDP client
access licenses, and probably a commercial product built for it.

## How it is done

Two Windows user rights, applied **to a group, once** — not per account:

| | |
|---|---|
| `SeDenyInteractiveLogonRight` | blocks the physical console |
| `SeDenyRemoteInteractiveLogonRight` | blocks Remote Desktop |

Both are on the group `sdsshonly`, and **`create.account`** joins every
account it makes to it, unconditionally.

**Network logon is not denied, and must not be.** Win32-OpenSSH
authenticates with a network logon — cleartext network logon for passwords, S4U
for public keys — so denying it would lock out the very access this exists to
preserve. **This is the trap in the design and it is the one thing to get
right.**

**It cannot be `sdusers`.** That group grants access to the data files, and
console/Remote Desktop denial is a separate question from data access — an
account could need one without the other. The two groups answer different
questions and must stay separate.

## An ssh session lands inside SD

`sshd_config` carries a global `ForceCommand`, so signing in over ssh puts you
straight into SD rather than at a Windows prompt.

**That applies to everyone who can reach ssh at all** — the rule is about the
route in, not about who took it. SDSYS is not among them: see
[SDSYS has no ssh door](#sdsys-has-no-ssh-door) below.

### The cost: scp and sftp stop working inbound

**`scp`, `rsync` and a general `sftp` session cannot push a file to this
machine over ssh**, for anybody who is `ForceCommand`'d into `sd`. The command
is forced, so there is no system file-transfer subsystem left to run. This is
the accepted cost of the boundary above.

**File transfer is the one way in, and it is closed as delivered.** SD has a
small sftp server of its own for plain-text files, and an account uses it by
typing `receive` (to bring files in) or `send` (to take copies of records out) in its
own SD session, then connecting an sftp client with the same ssh login. It is off
twice as delivered: the system switch `XFER` in `sd.conf` is 0, and every account's
`xfer-on` switch is off. The administrator turns on both, deliberately. Turning it on
lets that person bring text into their own account from another machine and take
copies of the account's records out, into one directory each way and nothing else;
there is no shell behind it. See *File transfer* in the Administrator set and
*Moving Files In and Out* in the User set.

**The cost is inbound, over ssh, only.** WinSCP or `scp` running **on** this
machine, connecting outward, makes it the *client*, and `sshd_config` is not
consulted at all. Outbound connections are not firewalled. An account can also
move a file by sitting at the machine, or through SD's own file access (an
editor, or an API client).

Remote-control tools that copy files are unaffected, and so are the console and
Remote Desktop.

> **A `Match Group administrators` exemption is not a way round this.** Beyond
> giving administrators a PowerShell prompt instead of SD — which is *more*
> access than the global form gives them — it may not even work: `sshd_config`
> takes the **first** obtained value for a keyword, and SD's block is inserted
> before the first `Match`, so a later `ForceCommand none` is not guaranteed to
> override the earlier global one. Pulling avoids the question entirely.

## Who may ssh in at all

`AllowGroups` in `sshd_config` is the second layer: the deny rights stop local
logon, `AllowGroups` decides who may connect at all — and it names one group,
`sdssh`. **Not `Administrators`, not SDSYS: only accounts `create.account` or
`modify.account` put in `sdssh`.** A session that is not a member is refused
at authentication, before sshd even reaches `ForceCommand`.

**A first install leaves `sdssh` empty**, so nobody can ssh in until an account is
given the route. The user who ran the installer gets it by ticking the installer's
"open every gate" box, or later through `modify.account` *name* `ssh`; an upgrade keeps
the ssh access the system had.

**SD limits ssh to accounts with the `sdssh` route and puts every one of those
sessions straight into SD.** The installer offers no choice about it; the page
*Before you install* describes it, with the scp cost stated plainly. A machine
with somebody else's ssh server is [turned away before the install
starts](01-installation.html#it-checks-the-machine-before-it-changes-anything).

**Your existing `sshd_config` is kept as `sshd_config.before-sd`, and
uninstalling SD puts it back.**

### If SD did not install your ssh server

SD never reconfigures or restarts an ssh server it did not install — it may be
managed by policy. On such a machine, apply the confinement yourself, once,
from an elevated prompt:

```
powershell -ExecutionPolicy Bypass -File "C:\Program Files\SD\allow-ssh-groups.ps1" -Installed
```

It checks the result with `sshd -T` and puts the original back if anything is
wrong, keeping a copy as `sshd_config.before-sd`.

It also **refuses outright** if `sshd_config` already carries an `AllowGroups`,
`AllowUsers`, `DenyGroups` or `DenyUsers` line — that is somebody's policy and
it is left alone.

## Signing in with a password, and with a key

**A Windows user that `create.account` makes signs in over ssh with its password, and only if
its account has the ssh route. It cannot sign in with a key, as delivered.** A key is a
second way in that the account's password does not control, so SD leaves it shut until
SDSYS opens it, account by account:

```
modify.account fred ssh-key-on
modify.account fred ssh-key-off
create.account user fred ssh ssh-key-on
```

Opening it means that whoever holds a private key for that user signs in without the
password, and nothing in SD can tell who holds a copy; leaving it off is the tighter choice.
The gate pages show where each account stands: the administrator's gate matrix has a column
for it (turning it on is Run in a box that says it reaches beyond SD), and every account's own
*What this account may do* page shows its own state.

* **Not everyone is affected.** Only a Windows user SD made. The user who ran the installer,
  a Windows user attached to an account, SDSYS and every user outside SD keep the ssh
  settings they had, and `ssh-key-on` is refused for them: their keys are their own.
* **An upgrade changes no existing account.** Accounts that existed before keep the key
  sign-in they had; only accounts made afterwards start with it off.
* **On a machine whose ssh server allows no password sign-in**, an account SD makes cannot
  use ssh at all until `ssh-key-on`.
* **A rule of your own wins.** A setting you wrote in the ssh server's configuration ahead
  of SD's block, that allows keys for the same user, is the one the server uses.
* **A backup made before this release** restores its account with key sign-in off.

SD does it with a Windows group, `sdsshnokey`, which the installer makes empty and
`create.account` fills; the ssh server's SD block ends with a rule that offers its members no
key. The Administrator Guide's *Accounts and Security* chapter has the whole of it.

## Reaching the machine from the network

**Port 22 is closed to other computers unless you tick the box during
installation.** The rule is scoped to `127.0.0.1,::1` otherwise.

To restrict it again, or to check it, run:

```
powershell -ExecutionPolicy Bypass -File "C:\Program Files\SD\ssh-firewall.ps1" -Installed -Restrict
```

It reports *"ssh is reachable FROM THIS MACHINE ONLY"*. Check the current
setting with `-Show`, or look at the rule **OpenSSH SSH Server (sshd)** in
`wf.msc`.

**Connecting to SD on your own machine is unaffected**, over IPv4 and IPv6
alike — Windows does not filter traffic that never leaves the machine, so
`ssh localhost` keeps working whichever way the setting is left. **A local-only
installation is served entirely by `ssh localhost`.**

## Per-account control

An account is told at creation which routes it may use. **Say nothing and it
gets `none`**; name the ones it is to have:

| | reaches SD by |
|---|---|
| `create.account user fred ssh` | a terminal session over ssh |
| `create.account user fred api` | **an API client only** — no terminal, and nothing on this page applies to them |
| `create.account user fred both` | either |
| `create.account user fred none` | neither — the default; reachable only with **`logto`** from another session |

**An `api` account never touches any of this.** No ssh session, no
`ForceCommand`, no port 22. For people running a GUI client against SD, that is
the account shape they want, and the ssh configuration on this page does not
apply to them.

`modify.account fred both` changes it afterwards — and remember the keyword
says what the access **is**, not what to add, so `modify.account fred api`
takes ssh away. See [Accounts](05-account-types.html), and the section on remote
administration below.

**A suspended account is refused after the connection is made, not before.**
`modify.account fred suspended` does not touch the `sdssh` group, so sshd still
accepts Fred's connection and SD still starts — and then refuses him:

```
Account FRED is suspended
```

**A suspension is an SD control, not a network one.** That is what makes
lifting it free: nothing was withdrawn, so nothing has to be restored. If you
need the connection itself refused, take the account out of `sdssh` too with
`modify.account fred none` — and remember you must then put it back by hand.

## What ssh-only does not mean

**The deny rights control *where* an account may log in, not *what it may
run*.** Confining a user to SD rather than to a shell is the separate
`ForceCommand` control above, and reaching the operating system from inside SD
is the separate `sh-on` and `os-on` switches of each account — see
[Administrator commands](06-administrator-commands.html#the-shell-sh).

**And ssh-only does not give users isolation from each other's data.** Every SD
process opens the database under the invoking user's own token, so everyone who
uses SD needs file access to the tree and can read another account's directory
from outside SD. See [Security](12-security.html).

## SDSYS has no ssh door

**SDSYS cannot ssh in, from this machine or any other.** There is no
exception for a loopback connection: SDSYS's Windows account is never added
to `sdssh`, because nothing but `create.account` joins that group and SDSYS
is not created that way. `AllowGroups` refuses the connection before
authentication even starts — there is no session for `ForceCommand` to ever
apply to. The API has a rule of its own for SDSYS, shut as delivered and opened
only by the administrator; see [API access](09-api-access.html). **Remote
administration over ssh is the separate account SDRADMIN, never SDSYS.**

**Nothing changes for ordinary accounts.** Every account `create.account`
makes reaches ssh from wherever its own `sdssh` membership allows, whether
or not the Windows account behind it happens to be a domain admin or a
member of `Administrators` — group membership outside `sdusers`/`sdssh`/
`sdapi` has never been what SD asks about.

### Where administration happens

**At this machine's own console only** — signing in to Windows as SDSYS,
which needs to be either physically at the keyboard or through a remote
desktop or remote-control product **installed as a service** (which Windows
treats as a local, consent-capable session). A per-user install of a
remote-control tool is not enough: it cannot display the Windows consent
prompt, and the operator sees a frozen screen instead.

### Why

Becoming SDSYS needs a screen Windows can draw its UAC consent prompt on.
That prompt is what makes elevation something a person agreed to, rather
than something that merely happened, and there is no route to SDSYS that
skips it — see [Accounts](05-account-types.html#sdsys-is-the-only-administrator).

**And the token an ssh session carries is not a filtered one.** OpenSSH runs
as a system service and builds the sign-in token itself, so the filtering
that applies to an ordinary local sign-in never applies to it. Admitting
SDSYS over ssh at all — local or remote — would hand out a session with no
consent prompt in front of it. Refusing the connection outright, rather than
trying to filter what it can do once inside, is what closes that.

### Administering SD from another computer

**SDSYS itself never signs in over ssh, and that is deliberate.** Use the
console, or a service-installed remote desktop, signed in as SDSYS. To manage
SD accounts from another computer, the administrator can open remote
administration for the separate account SDRADMIN with `remote.sdsys on`; it
is shut as delivered, and the Administrator Guide's chapter *Remote
Administration over ssh* says what opening it means for security. An account
that needs ordinary, non-administrative work from another machine was never an
administration question — give it its own `ssh`/`api`/`both` route with
`create.account` or `modify.account`.

**Scheduled work that must run as SDSYS** is set up at the console with
`set.job`, which hands it to Windows Task Scheduler; see the Administrator
Guide's chapter *Scheduled Jobs*.

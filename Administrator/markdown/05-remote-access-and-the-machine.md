Title: Remote access and the machine
Subtitle: The four verbs that change Windows rather than SD, and the one thing they all require.

Most administrator verbs change something inside SD. These four change the
machine SD is running on: whether an ssh server exists, who may reach it, whether
SD opens its API socket, and whether `sd` runs from any directory.

| | |
|---|---|
| `ssh.server` | adds or removes the Windows OpenSSH server |
| `remote.ssh` | decides who may reach it |
| `remote.api` | decides whether SD opens its API socket, and who may reach it |
| `append.sd.path` | puts SD's program directory on the Windows system PATH, or takes it off |

> **None of these gives SDSYS remote access, and no setting of these four verbs does.** Opening
> ssh or the API to other computers opens it for ordinary accounts only — and
> of those, only the accounts SDSYS has given the route (`ssh`, `api` or
> `both`, in `create.account` and `modify.account`, or `files-on`, the
> narrower files-only API route), since a new account has none of them. **SDSYS
> has neither route under any setting these four verbs
> control** — it is never joined to `sdssh` or `sdapi`, so opening a route
> here does not touch SDSYS at all. The administrator's own remote doors are
> separate and shut as delivered: `remote.sdsys on` opens remote administration
> for the account SDRADMIN over ssh ([Remote Administration over ssh](22-remote-administration-over-ssh.html)),
> and `remote.sdsys api on` opens SDSYS's API login for chosen addresses
> ([Remote Administration through the API](22a-remote-administration-through-the-api.html)).
> Administration needs a session Windows can show a consent prompt on, which
> means the console, or a remote desktop or remote-control product installed
> as a service. The operating system access page covers this in full.

**An account that has the ssh route signs in with its password, not a key, as delivered.**
Key sign-in for a Windows user SD made is a separate, per-account loosening
(`modify.account` *name* `ssh-key-on`), and `remote.ssh on` does not open it. See *Signing in
over ssh with a key* in [Accounts and Security: The Home Screen, ssh Keys and Passwords](01-accounts-and-security-8-home-screen-ssh-keys-passwords.html#signing-in-over-ssh-with-a-key-ssh-key-on-and-ssh-key-off).

> This document is separate so that it can be withheld. It links to nothing
> outside the administrator set. Where a page in another set is worth naming,
> it is named in words.

SD folds case, so a command may be typed in either case. Commands are shown
here in lower case.

## All four need SDSYS, including to report

Each of them begins by testing the administrator flag, and stops if it is not
set:

```
:ssh.server
Command requires administrator privileges
```

That was run from an ordinary account. **The test runs before the keyword is
read, so the reporting forms are refused too** — there is nothing softer
about asking one of these verbs to just report the current setting.

The reason is the work they do rather than the information they give. Each one
reaches Windows through SD's elevated helper, and a session that is not SDSYS
has no helper to reach it through. Reading the answer costs the same rights as
changing it: `Get-WindowsCapability` cannot report whether a Windows capability
is installed without administrator rights either.

**There is no route to this that does not already carry the flag.** Signing
in to Windows as SDSYS and starting `sd` elevated is the only way in, and it
sets the flag at session start; a session that reached an ordinary account by
`logto` never had it, and `logto sdsys` from there is refused unless the
session started in SDSYS — see
[SDSYS is the only administrator](01-accounts-and-security.html#read-this-before-anything-else-being-sdsys-is-the-whole-of-it)
in this set's own *Accounts and Security* chapter.

## Every one of them reports when given no keyword

```
ssh.server
remote.ssh
remote.api
append.sd.path
```

With no keyword each reports the current state and changes nothing. This is the
supported way to answer "how is this machine set up?", and for ssh it is the
only reliable way — see below.

## ssh.server

```
ssh.server {install | remove}
```

### Finding out whether a server is installed

**Windows 11 does not list the OpenSSH server in Settings → Apps, and it has
never appeared in Control Panel → Programs and Features.** Somebody looking
there concludes it was never installed, which is the wrong conclusion and an
easy one to reach.

It is a Feature on Demand, not a program. In Windows 11 it lives under
**Settings → System → Optional features**; in Windows 10 it was under
Settings → Apps, which is where anyone who learned this on Windows 10 will
look first.

The PowerShell route is not a fallback either, because `Get-WindowsCapability
-Online` needs administrator rights even to read.

So `ssh.server` with no keyword is the answer: it reports, changes nothing, and
works because it goes through SD's elevated helper.

```
The OpenSSH server is installed and running.

Who may reach it is a separate setting - use "remote.ssh" to see or change it.
```

### install

Where the server comes from depends on how SD was installed. When the installer
was given Microsoft's OpenSSH installer (an `ssh-server` folder beside it), it
keeps a copy in the SD folder, and `ssh.server install` uses that copy: a few
seconds, no network, and no question first.

Without that copy the server is Windows' own capability, and it comes from
Windows Update. It can take several minutes, and up to about an hour on a slow
machine or connection, with little on screen while it runs. The verb asks before
starting for that reason.

After the capability Windows needs a restart before the service exists, so no
SD account can sign in until the machine has been restarted. The server from the
OpenSSH installer normally starts at once.

### remove

`remove` asks first, and the question is not a formality. Accounts SD creates
sign in over ssh or over the API and are denied the console and Remote Desktop.
For an account that has only ssh — including at this keyboard, where it arrives
by `ssh localhost` — removing the server takes away its only way in.

A server that came from Windows' capability is staged behind a reboot. Windows
reports success while `sshd.exe` is still on disk and the service is still
running, so ssh continuing to work afterwards is expected and is not a fault.

A server that came from the OpenSSH installer is removed at once: the service
and `sshd.exe` are gone when the verb returns, and no restart is needed. The
verb says which of the two happened.

**One consequence is worth knowing before you remove it.**
`C:\ProgramData\ssh` is left in place, because neither removal deletes it. It
holds the host keys and `sshd_config`. That matters for one thing: running the
SD installer on this machine again. Setup compares `sshd_config` against the
copy the server ships, `sshd_config_default` — and that copy went with the
server, so Setup cannot tell whether the configuration has been edited and stops
rather than guess.

`ssh.server install` is not affected: it puts the server back and
`sshd_config_default` comes back with it. Remove the directory as well only if
you do not intend to run an ssh server on this machine again.

## remote.ssh

```
remote.ssh {on | off}
```

| | |
|---|---|
| `on` | other computers may connect over ssh, on every type of network |
| `off` | only this computer may connect |

It takes effect at once, needs no restart, and disconnects nobody.

**`off` does not stop the server.** It scopes the OpenSSH server's inbound
firewall rule to `127.0.0.1` rather than disabling it — every such rule:
`OpenSSH-Server-In-TCP`, and any displayed as `OpenSSH SSH Server ...` — and that
distinction is load-bearing: disabling the rule would also break `ssh localhost`,
which is how an SD account signs in at this keyboard. To remove the server
itself, use `ssh.server remove`.

**When the SD installer installed the ssh server, `off` also makes it listen on
this computer only** (`127.0.0.1` and `::1`, a block SD writes in `sshd_config`),
and `on` takes that block out. A server that was already there, or one added
later with `ssh.server install`, is not reconfigured: only its firewall rule is
narrowed. **On such a server, a network type on which Windows Firewall does not
filter (firewall off for it, or incoming allowed by default) still lets other
computers reach ssh after `off`**; `remote.ssh` with no word says so.

**`on` checks that the server really listens for other computers** (2.0-1). If
the server's own `sshd_config` (`C:\ProgramData\ssh\sshd_config`) holds a
`ListenAddress` line that keeps it on this computer only, `on` still opens the
firewall rule but says *Remote ssh access is NOT on* and names the file, and the
installer's closing page says *ssh access for other computers is NOT ENABLED*.
SD does not change that file for a server it did not install: remove the line,
restart the server (`Restart-Service sshd` in an elevated PowerShell), then run
`remote.ssh on` again.

If there is no ssh server, the verb says so and points at `ssh.server install`
rather than reporting a state it cannot have.

## remote.api

```
remote.api {on | local | off}
```

| | |
|---|---|
| `on` | SD listens on port 4247 on every address and other computers may connect, on every type of network |
| `local` | SD listens on `127.0.0.1:4247` only, and only this computer may connect |
| `off` | SD opens no API socket at all |

**There are two axes here and the verb sets both.** `APIPORT` in `sd.conf`
decides whether SD opens a socket at all, and `APILOCAL=1` beside it makes that
socket listen on the loopback address only; the firewall rule decides who may
reach it. `local` sets both narrow: a loopback listener and the rule shut, so
Windows never asks whether to let SD's listener through, as it did when
`local` still listened on every address.

**A move between `on`, `local` and `off` takes effect within ten seconds**
(2.0-1): SD moves its API socket without a restart, and no session ends. The
firewall part takes effect at once. `sd.conf` keeps the setting for SD's next
start.

**`restart` and `no.restart` are still accepted after the word**, and change
nothing; until 2.0-1 SD opened its socket only when it started, and they
answered whether to restart it.

If the listener is set but the firewall rule cannot be written, the verb says
which half succeeded and prints the two commands that set the rule by hand.
This is a real state and not a theoretical one: the setting and the rule are
different objects and either can fail on its own.

**A Windows firewall Block rule wins over SD's own rule, and SD reports one but
never removes it.** Windows makes such a rule when somebody presses Cancel at
its "allow this program through the firewall?" alert for `sdwind.exe`, and an
administrator or another tool may make one on purpose. While an enabled inbound
Block rule covers `sdwind.exe` (the program SD's API listens in) or TCP port
4247, other computers cannot connect, whatever `remote.api on` set. So
`remote.api on`, `remote.api` with no word, and the `tool.remote` page each name
the rule:

```
WARNING - the Windows firewall rule "<display name>" (<name>) BLOCKS the API,
so other computers cannot connect until it is disabled or removed
```

SD leaves the rule alone because it may be somebody's deliberate choice. To let
other computers in, an administrator disables or removes it in Windows Defender
Firewall with Advanced Security (`wf.msc`, Inbound Rules), or from an elevated
PowerShell with the name the warning gives:

```
Disable-NetFirewallRule -Name "<name>"
```

Doing so opens the API port to every computer the network lets reach this one,
subject to SD's own rule and SD's sign-in.

## Every network, and how to close some again

**SD opens its port on every network.** When ssh or the API is turned on for
other computers (by the installer's box, `remote.ssh on` or `remote.api on`), SD
sets the firewall rule to any address and to every type of network Windows
knows — Domain, Private and Public (the rule's Profile is `Any`) — so a remote
worker or a travelling administrator reaches SD whatever Windows calls the
network the computer is on. The rules are the OpenSSH server's own for port 22
(see `remote.ssh` above) and SD's own `SD-API-In-TCP` for port 4247.

**Security suggestion: close the port on networks that should not reach it.**
If a type of network should not reach SD (Public, for a laptop on hotel or airport
networks, say), take that type off the rule yourself. See what type Windows calls
the network now, and which types each rule covers:

```
Get-NetConnectionProfile
Get-NetFirewallRule -Name SD-API-In-TCP | Format-List Name, Profile, Enabled
Get-NetFirewallRule -DisplayName 'OpenSSH SSH Server*' | Format-List Name, DisplayName, Profile, Enabled
```

Keep a rule off Public networks, in an elevated PowerShell (the rule keeps the
change across restarts):

```
Set-NetFirewallRule -Name SD-API-In-TCP -Profile Domain,Private
Get-NetFirewallRule -DisplayName 'OpenSSH SSH Server*' | Set-NetFirewallRule -Profile Domain,Private
```

Or in Windows Defender Firewall with Advanced Security (`wf.msc`): Inbound
Rules, the rule, Properties, Advanced, Profiles. Close ssh on every OpenSSH rule
the second command lists, or another one still lets other computers in.

**Or narrow it by address.** You may instead limit a rule to some remote
addresses (Properties, Scope, Remote IP address). `remote.ssh` and `remote.api`
then report the door as "ON for some addresses only" and name the addresses.
SD keeps that narrowing as it keeps the network types (below): an upgrade
leaves the rule as it is, and when the uninstaller keeps `sd.conf` with the API
on, the next install puts the API rule back on the same addresses (2.0-1).
Only `remote.api on` or `remote.ssh on` opens the rule to every address again.

**SD shows and keeps your choice.** `remote.ssh` and `remote.api` with no word
then report the door as "OFF on some networks" and name the types on which other
computers may still connect; the installation check (`check-install.ps1`) lists
it as information, with the command that reopens it. Both verbs also say where
Windows Firewall does not filter a type at all (so other computers reach SD
whatever its rule says) and where it blocks all incoming connections, and
`remote.ssh` names any Block rule that wins over SD's, as `remote.api on` does
(above). An upgrade keeps the choice: it does not change whom either rule admits.
The uninstaller leaves the OpenSSH rule as it is, and the API rule too when it
keeps `sd.conf` (2.0-1); it removes the API rule only with the configuration.
When it keeps `sd.conf` with the API on, the next install sets the API rule
again on the same types (if they could not be read, on every type, and the
closing page says so). **Only `remote.ssh on` or `remote.api on`, or ticking the installer's
box again, opens every type of network again.**

**"ON" means this computer lets the connection in; it says nothing of the
networks in between** (2.0-1). `remote.ssh` and `remote.api` read this computer's
listener and its Windows Firewall rules, and nothing else. For an administrator
who travels, or a remote worker outside the building, other things can still
stop the connection, and SD neither sees nor changes them:

- a router between the internet and this computer forwards nothing until a
  port forward for 22 or 4247 is set on it (and its address may change unless
  the provider fixes it);
- a cloud server has its provider's firewall (a security group or network
  firewall) in front of it, which must allow the port as well;
- a firewall other than Windows Firewall (part of a security suite, say) is not
  read: SD reports ON whatever it does. Allow the port there yourself.

Test from outside before you rely on it: `ssh <user>@<address>` from another
network, or a client's login to port 4247. Opening a port to the internet
exposes the login to everyone who finds it; prefer a VPN, or a rule limited to
your own addresses.

## append.sd.path

```
append.sd.path {on | off}
```

| | |
|---|---|
| `on` | put SD's program directory on the Windows system PATH |
| `off` | take it off |

This is what lets `sd` run from any directory rather than only its own.

**It is the system PATH, not the user's.** The value lives under
`HKLM\...\Session Manager\Environment`, so the change applies to every account
on the machine. A terminal that is already open keeps the PATH it started with;
open a new one to see the change.

Turning it off does not make SD unreachable. `sd` still runs from its own
directory or by full path, and `append.sd.path on` puts it back.

### Why this verb exists

It is not symmetry with the other three. The installer's PATH tickbox could set
this once and never again: nothing removed the entry except the uninstaller, so
clearing the box on a later run did nothing at all. An upgrade shows no tasks
page whatsoever, on the principle that an administrator who wants to make
further choices has command-line tools for them — and that left the PATH
setting with no way to be changed after the first install. This is that tool.

### Why it is not called set.path

Inside SD, *path* already means the **account's** path: `pathname` is a VOC
keyword, `where` prints the account pathname, and `@path` holds it. `set.path`
would read as setting that. `os.path` collides with the notion of a host
filesystem path. `append.sd.path` cannot be read as either.

## Everything that reaches SD from outside, on one screen: `tool.remote`

```
tool.remote
```

A full-screen page in SDSYS's VOC only (a window of 140 columns by 43 lines or more) of six views,
chosen with the keys `1` to `6`:

| View | What it shows and does |
|---|---|
| `1` doors | what `remote.api` and `remote.ssh` say with no keyword: **the machine's own answer**, read back from `sd.conf` and the firewall rules, not what the page meant. `A` changes the API (`on`, `local` or `off`) on a form and runs `remote.api ... no.restart`, so nothing is asked on the terminal. When the change needs a restart (to or from `off`), a box says why, that a restart signs out everyone using SD and ends this session too, and offers **Restart** or **Not now** (the default): Restart closes the page, clears the screen, says SD is restarting and restarts it (the window closes), Not now leaves the change for SD's next start; `S` changes ssh (`on` or `off`) at once. Each starts on `off`. Turning either **on** lets other computers reach this one, and its box says so; Run is the one step, with no word typed |
| `2` routes | every user account with the doors it has (`ssh`, `api`, `files`, `files-write`, `files-admin`) and the NET gate, and in words how it can be reached: a door is membership of its Windows group. It only shows: the switches are `tool.gates`'s |
| `3` servers | the SDNet servers of the `netservers` file: name, address, remote account and mode, the pin shortened, the local accounts that may use it. `X` deletes the one under the cursor (`delete.server`, which does not ask itself, so the box is the question). `N` asks every field, checks them the way `set.server` does and gives **the terminal to the verb**, whose `connect` step shows the key the server presents and asks whether to trust it |
| `4` connected | every session now by the door it came through: the user number, the kind (user, api, sdnet, phantom), the login user, the account and where it came from |
| `5` TLS | this machine's TLS identity as `settings.report` gives it: the certificate fields and the public-key hash another SD server pins. Never the private key |
| `6` remote administration | what `remote.sdsys` says with no keyword: the walls that remote administration for SDRADMIN stands behind, one line each (shut as delivered). `O` opens it (after its box; no word is typed) and gives **the terminal to the verb**, because the first opening makes the account and asks its Windows password twice; `F` shuts it. See Remote Administration over ssh. Below the report are two fields, **Local ssh users** and **Local API users**: the Windows users who may reach SDSYS from this computer, both empty as delivered. Up and Down choose a field; `U` adds a name to it (its box shows the warning; the name is not typed again), `X` removes a name chosen from the list, `C` clears the list. See [Reaching SDSYS from Your Own Login](22b-reaching-sdsys-from-your-own-login.html) |

**`A` ends no session.** A move between `on`, `local` and `off` takes effect within ten seconds: SD moves
its API listener without a restart.

`remote.api`, `remote.ssh`, `delete.server`, `remote.sdsys off` and `local.sdsys` with `add`, `remove` or `clear` run through the routine all the toolkit pages use, each only after a
box that shows the command and what it does was answered Run (**Cancel is what Enter chooses**); while the change runs the status line says
"Making the change (a few seconds)...";
`set.server` and `remote.sdsys on` are run by the verb itself on the terminal, after the same box. The verbs
ask for the administrator again and write their own audit lines; the page writes nothing. `F5` reads
everything again, `F1` explains the page and `Ctrl-Q` leaves. Opening the page writes the audit line
`tool start app=tool.remote`.

## When a change fails

All four report a failure rather than falling silent, and every failure message
names what did not happen and confirms that nothing was changed. Two status
values recur and mean different things:

| | |
|---|---|
| status 1 | Windows refused the change, or SD is not running elevated |
| status -1 | the helper could not be run at all |

`remote.api` adds status 2, which means `sd.conf` could not be read — missing,
unreadable, or carrying no `APIPORT` line to recognize.

**For a BASIC program that runs one of them**: `remote.api` and `remote.ssh`
set `@SYSTEM.RETURN.CODE` to 0 when the change was made and to a negative number
when it was refused or failed, as the account commands do. A change that took
effect also writes an audit record, `remote.api on`, `remote.api local`,
`remote.api off`, `remote.ssh on` or `remote.ssh off`.
